---
title: "Analysis of a proprietary mesh network protocol"
source: "Quarkslab"
url: http://blog.quarkslab.com/analysis-of-a-proprietary-mesh-network-protocol.html
published: 2026-12-22
fetched: 2026-12-23T10:00:49.236323+08:00
category: "协议安全"
score: 8.8
keywords: ["firmware", "iot", "ble"]
sha256: cb2f0f0f90ff38413067fa45aed5e163d239371f196e9d885ae4e344beab7e2f
bytes: 24895
truncated: false
body_mode: fulltext
kind: practical
status: published
published_at: 2026-12-23T10:09:19.673967+08:00
---

# Analysis of a proprietary mesh network protocol

> 来源：Quarkslab · 2026-12-22 · [原文](http://blog.quarkslab.com/analysis-of-a-proprietary-mesh-network-protocol.html)
> 自动抓取快照，仅供安全研究参考；版权归原作者所有。

## 收录理由

- **核心**：Quarkslab 逆向 Telink Mesh 私有 mesh 协议（用于 Awox 等 IoT 厂商设备，基于 BLE 射频基础）：自建抓包/注入测试台，发现**可破解的加密密钥、不安全的 OTA 任意 flash 读写、BLE 认证绕过**，可劫持会话甚至 RCE，最终控制整个 mesh 网络。
- **价值**：私有 mesh 协议长期是黑盒，这篇把“无线电层抓包 → 固件分析 → 协议还原 → 多类漏洞”走通，影响面覆盖整网设备（灯、传感器等）。
- **难度**：极高 —— 需要 BLE 射频实验、固件逆向、协议状态机与利用开发。

Posted Tue 22 December 2026
 Author Benoît Baguelin
 Category  Reverse-Engineering
 Tags reverse engineering, mesh networks, bluetooth low energy, BLE, proprietary protocol, vulnerability, Telink, IoT, 2026

Telink Mesh, a proprietary mesh network protocol used by IoT vendors, was reverse-engineered through radio and firmware analysis. The research uncovered several vulnerabilities: a crackable encryption key, insecure OTA updates enabling arbitrary flash read/write, and BLE authentication bypasses allowing session hijacking and even remote code execution, together giving an attacker full control over the mesh network.

## Introduction

Telink Mesh is a proprietary communication protocol for mesh networks, designed by the company Telink Semiconductor, and built on the radio foundations of the Bluetooth Low Energy standard. This protocol is deployed in the domestic IoT ecosystem, notably by the vendor Awox. Mesh devices also provide a Bluetooth Low Energy gateway, that has already been reverse-engineered and documented to access the custom mesh network, but the proprietary protocol used to make devices communicate over the air still remains a black box.

In this analysis, we will open that box and look inside.

## Analysis of the radio protocol

First, we built a test environment that let us capture and inject radio frames into the mesh network. Our analysis of the Telink Mesh protocol first focuses on the protocol as implemented by Awox, a company whose SmartLight product line runs on this protocol. So the testbed comprises a minimalist mesh network made up of three devices: a connected Awox light bulb, a remote control, and an Android test phone running the companion mobile app.

Our testbed

The communication architecture of this setup relies on two protocols working side by side:

- The mesh network: the remote and the bulb communicate with each other using the Telink Mesh protocol together, they make up our minimal two-node mesh.
- The control interface: the smartphone, through the mobile app, interacts with the bulb and the remote using the BLE protocol.

To interact with our mesh network, we rounded out the test environment with a radio setup: two dongles based on the Nordic Semiconductor nRF52840 SoC, configured to run the WHAD framework. We'll be using WHAD in PHY mode, giving us direct control over the physical layer : modulation parameters, frequencies, sync word...

This setup let us dig into how the packets are put together. The frame structure follows the standard BLE protocol up through the L2CAP layer. Above that, we find the Telink Mesh payload. A command-type packet is illustrated below:

Structure of a Telink Mesh command packet

The SNO is a sequence number, while the SRC, DST, and TTL fields handle packet routing. The Opcode and Params make up the actual payload data of the packet.

Security here rests on two separate mechanisms. The first is a pair of credentials, the mesh name and the mesh password, each 16 bytes long, identical across all nodes in the network and delivered by the companion app. This pair is used to derive the access address, which keeps networks isolated from one another, and it doubles as the authentication credentials for the devices' BLE interface.

The second mechanism is the LTK: a 16-byte symmetric secret key, likewise handed out by the companion app over BLE and shared by every node on the network. It's used to encrypt the packet payload (shown in green), while a 4-byte MIC ensures data integrity. The cryptographic scheme in use closely mirrors the AES-CCM construction, pairing CTR-mode encryption for confidentiality with a CBC-MAC for integrity.

### First vulnerability

There's already a first vulnerability specific to Awox's integration here. Its only prerequisite is radio proximity, and it lets us decrypt all mesh communications, and also inject new ones. The exploited flaw is the weakness of the LTK. It is generated on Awox's servers and is only 8 characters long, drawn from the set 0-9 a-f. The key is then left-padded with zeros to reach 16 bytes: there are only 16816^8 possible values, roughly 4 billion, making an online brute-force attack feasible. A full key-space scan takes approximately 4 minutes on a 16-core machine.

## Analysis of the firmware

To continue our protocol analysis and dig into its implementation, we turned to firmwares running it. We started by extracting the APK of Awox's mobile app Smart Control, where we found a stash of over 130 binary firmware images, bundled in there for the purpose of updating devices.

These firmwares, however, were compiled for the TC32 architecture, a proprietary instruction set developed by Telink. It runs on a 32-bit architecture, but its instructions, much like ARM's Thumb instruction set, are encoded on 16 bits. In fact, it's a close derivative of ARM9's 16-bit Thumb, though not compatible with it. Analyzing our firmware in Ghidra therefore meant first building our own Sleigh specification for this instruction set.

We started from the `Ghidra_TELink_TC32` project, which had already sketched out a spec for the TC32 instruction set, but the Sleigh definitions for instructions were still missing. Filling those in became our next task, sped up considerably with the help of an LLM, Claude in this case. Still, what came out of that process was nowhere near usable on its own; it took several days of manual and LLM-assisted testing and iteration to land on a decompilation we could actually trust. Each iteration was checked against Ghidra's native emulator: code that emulated cleanly, without crashing or misbehaving, was a solid signal the Sleigh spec was on the right track. Once main_loop executed without issue, the spec had proven itself reliable enough to power a usable decompilation of the firmware and, more broadly, to underpin the rest of our static analysis and fuzzing work.

We also wanted to observe the firmware running live. So we picked up an official Telink programmer (the BDT) and flashed a bulb firmware pulled from the APK onto a TLSR8266 chip, a SoC with a built-in 2.4 GHz radio. Our model (the TLSR8266F512) comes with 16 KB of RAM and 512 KB of flash memory. Flashing the firmware is done via the SWS protocol.

The operation was a success: the remote started behaving like a bulb on the mesh network, and just like that, we had ourselves a dev board.

The Telink BDT programmer and our dev board / bulb

## Beyond the OTA boundary

In the following sections, we'll analyze the protocol as implemented in a minimal firmware, built from the official Telink SDK and flashed onto our dev board, so we can examine it in full, particularly to look into the OTA-over-mesh functionality, which isn't present in the Awox devices we analyzed.

The protocol provides built-in mechanisms for OTA updates across the mesh network. These rely on a master/slave topology: slave nodes both execute and relay packets to one another, while the master node acts as the bridge between the BLE interface, which drives the process, and the mesh network, broadcasting the corresponding packets out to the rest of the nodes.

The OTA-over-mesh implementation relies on a simple chunk-based mechanism to transfer firmware images. Firmware data is split into 13-byte chunks, each identified by an index. During an update, this index is used to determine the corresponding location within the OTA flash region.This mechanism also provides a recovery procedure: if a slave misses one or more chunks, it can report their indices to the master, which retransmits the corresponding data.

While reverse-engineering this mechanism, we found that the chunk index is implicitly trusted by both sides of the OTA exchange. Neither the master nor the slave properly checks that the resulting flash address belongs to the firmware image currently being transferred. The consequences differ depending on the affected node:

- on the master, an attacker can abuse the recovery mechanism to read arbitrary flash contents;
- on the slave, an attacker can provide out-of-range chunk indices to write outside the OTA region.

### Arbitrary flash read on the master

The first vulnerability affects the master node and allows an attacker to read arbitrary data from its flash. Exploitation requires the knowledge of the LTK. The update can be initiated either directly over BLE or through the mesh network. In both cases, the master must have an active authenticated BLE connection before the OTA procedure actually starts.

During the update, the master broadcasts data using opcode 0xC6, followed by firmware data chunks:

   Opcode Vendor ID Index Flash data (13 bytes)     `0xC6` `0x0211` Index `XXXXXXXXXXXXXXXXXXXXXXXXXX`

Once the transfer is complete, the master sends 0xC7 packets indicating that the update has finished and allowing slaves to report chunks they may have missed. A legitimate slave can then send a 0xC8 packet containing the indices of missing chunks. The master processes these indices and retransmits the corresponding firmware chunks using 0xC6 packets. The recovery mechanism therefore implicitly assumes that a requested index corresponds to a chunk belonging to the firmware image.

This assumption is never enforced. The requested index is directly used to determine which region of flash should be returned. There is no bounds check ensuring that the requested chunk belongs to the firmware image. Since each chunk contains 13 bytes, the corresponding flash address can be expressed as:

```
flash_address = chunk_index × 0xD
```

An attacker can therefore request an arbitrary chunk index and cause the master to return data from an unintended region of its flash.For example, suppose the mesh password is stored at 0x77020. The two chunks covering this region start at:

```
0
x9278

×

0xD

=

0x77018

0
x9279

×

0xD

=

0x77025
```

Requesting these two indices causes the master to retransmit the corresponding flash contents:

   Opcode Vendor ID Index Flash data     `0xC6` `0x0211` `0x9278` `XXXXXXXXXXXXXXXXXXXXXXXXXX`   `0xC6` `0x0211` `0x9279` `XXXXXXXXXXXXXXXXXXXXXXXXXX`

The legitimate missing-chunk recovery mechanism has therefore been transformed into an arbitrary flash read primitive.

The attacker can request data throughout the accessible flash range, from 0x0 to 0x7FFFF, potentially exposing sensitive information stored outside the OTA firmware image, including mesh credentials.

Leak of the mesh password in a OTA data packet

In this received packet, we can see the start of the mesh password, 31 32 33 34, which spells out 1234, the default password, right at the end of ota_data.

### Arbitrary flash write on the slave

The same lack of bounds checking affects the slave side of the OTA implementation. In this case, instead of causing the device to return data outside the firmware image, an attacker can make it write firmware data outside the intended OTA region.

Unlike the previous vulnerability, no OTA process needs to be running beforehand. The attacker first makes the target slave believe that a legitimate firmware update is starting by sending the standard OTA-start packet:

   Opcode Vendor ID Parameters     `0xC6` `0x0211` `01 ff 00 ff 00 ff 04 00`

The first two bytes, 01 ff, indicate the beginning of the OTA procedure. The following four bytes contain the advertised firmware version:

```
00

ff

00

ff
```

Interestingly, only the second and fourth bytes of this field are checked by the slave. Setting both to 0xFF therefore makes the advertised version appear newer than the currently installed firmware, ensuring that the update is accepted. The final 0x04 flag is also required for the OTA procedure to proceed.

Once the slave has entered OTA mode, the attacker can send firmware chunks using the standard 0xC6 format. The chunk index is again trusted without being checked against the actual firmware boundaries. On the slave, the beginning of the writable OTA region is at 0x40000. The destination address is therefore determined by:

```
flash_address = 0x40000 + chunk_index × 0xD
```

where 0xD corresponds to the 13-byte data field carried by each OTA packet.

Flash memory layout

By supplying an out-of-range index, an attacker can redirect the write outside the legitimate firmware image and modify flash addresses from 0x40000 to 0x7FFFF. This region contains not only firmware data but also persistent device configuration, including mesh credentials.

There is, however, an important limitation to this primitive. The target uses NOR flash. Unlike RAM, a regular flash write can only change bits from 1 to 0. Restoring a bit from 0 to 1 requires erasing the corresponding flash sector first. The attacker cannot arbitrarily replace existing bytes. Instead, the primitive effectively allows bit clearing. This limitation does not prevent meaningful attacks. Security-sensitive configuration can still be deliberately corrupted by clearing selected bits.

For example, the mesh password is stored at 0x77020. Because the 16-byte password does not align with the 13-byte OTA chunk size, two consecutive out-of-bounds chunks are required to cover it. For the first chunk, bytes preceding the password are set to 0xFF. Writing 0xFF to NOR flash leaves those bytes unchanged, while the bytes overlapping the beginning of the password are set to 0x00:

   Opcode Vendor ID Index Data     `0xC6` `0x0211` `0x43B3` `FF FF FF FF FF FF FF FF FF 00 00 00 00`

The second chunk covers the remainder of the password:

   Opcode Vendor ID Index Data     `0xC6` `0x0211` `0x43B4` `00 00 00 00 00 00 00 00 00 00 00 00 FF`

The surrounding bytes remain unchanged while the 16-byte password is cleared.

If the password is stored in plaintext, this results in a zeroed password. If it is stored encrypted, the resulting value depends on the encryption scheme, but the underlying persistent credential is still corrupted. Once the password has been reset, the standard pairing procedure can be used to configure a new password.

## A look at the BLE interface

Our analysis has so far focused on inter-node communications within the mesh network via the Telink Mesh protocol, but the protocol doesn't operate in a vacuum: it's always deployed alongside a BLE interface. The two protocols are independent on the radio side, yet interdependent in practice. Out of curiosity, we decided to take a look at this side of the Telink Mesh ecosystem as well.

### Session compromise

We first need to get a clear picture of how authentication works on the BLE interface. It doesn't rely on the standard BLE Security Manager layer. Instead, it uses a proof-based system.

Authentication protocol on the BLE interface

To get an authenticated session, we've got two paths open to us.

The first option is to hijack a legitimate session. This technique, named [InjectaBLE](https://laas.hal.science/hal-03193297), exploits a known weakness in the BLE standard, and is built natively into the WHAD framework. The idea is to steal an already-active BLE connection: by syncing to its parameters (channel, connection interval, access address), an attacker can force one of the two connected devices off the link by injecting a specific control packet (such as a connection-termination or an update packet), then slide into the now-vacant spot. This way, the attacker seamlessly takes over the established authenticated session.

The second method takes advantage of a flaw in the authentication protocol that lets the authentication message random1 || proof be replayed. Since the challenge isn't a unique, server-generated token, we're free to reuse the authentication message from a legitimate client. We can either sniff it off the air with WHAD, though that means being nearby at the exact moment authentication happens, or just grab it straight from the bulb.

Indeed, the vulnerability boils down to a missing buffer reset on the pairing characteristic: when a legitimate device writes its challenge to authenticate, then disconnects once the exchange wraps up, the firmware never clears that buffer, its contents just sit there unchanged until the device is rebooted.

In practice, all an attacker has to do is connect to the device after a legitimate client has authenticated and disconnected, then send a simple read request on the pairing characteristic. That's enough to get back the random value and its associated proof, exactly as computed by the previous client. From there, replaying that same content as is in a write to that same characteristic is all it takes to get authenticated, all without ever needing to know the mesh name or the mesh password.

### OTA : Open To Anything

Getting an authenticated session is a first step, but it's barely a problem in itself. There's an application-layer security mechanism that depends on the session key: every command is encrypted using the secret session key established during pairing, and integrity is guaranteed by a MIC.

Every characteristic? Not quite. The OTA characteristic is the exception: its packets don't need to be encrypted. On top of that, firmwares aren't signed or verified in any way whatsoever.

So we can build our own firmware, grab an authenticated session, and corrupt the device. We put together a minimal firmware whose sole behavior was to broadcast its mesh password in plaintext, in place of the mesh name, in the BLE advertising packets. Using an authenticated session, this firmware was pushed to the target device over OTA. The update was accepted without a single check, and the expected behavior followed: the mesh password was broadcast continuously and in plaintext, confirming that our arbitrary code had indeed been deployed and was running.

BLE advertising packet broadcasting the mesh password in plaintext seen in Wireshark and nRF connect mobile app

Now that we've got the password in hand, controlling the rest of the mesh network becomes much easier.

### Session key compromise

But we can actually take this further. Remember, the application layer is protected by a session key established during authentication.

As it turns out, the protocol includes a feature accessible via the pairing characteristic for retrieving the mesh network's LTK. It relies on a proof mechanism similar to the one used in the initial pairing: the client sends a random value along with its proof, and the server checks whether it's valid. If it is, the server derives a temporary session key from the client's random value, then sends back the LTK encrypted with that temporary key.

The vulnerability lies in how this temporary session key is handled when the proof fails. It's only reset once the proof succeeds and the LTK has actually been returned; if the proof fails, however, the key retains the value just derived from the random value supplied in the request: a value the attacker knows in full.

Session key compromise mechanism

So, if a client sends the proof aa aa aa aa aa aa aa aa bb cc dd ee ff 11 22 33, the new session key becomes aa aa aa aa aa aa aa aa 00 00 00 00 00 00 00 00.

Great! We now have full control over the application-layer commands, just as if we knew the mesh name and mesh password all along.

### Decryption overflow

We can push things even further.

When decrypting BLE packets, the length of the payload to decrypt is derived from the L2CAP length. But that length isn't sanitized. The result? We can decrypt way more than just our payload, up to 230 bytes beyond it. Let's take a look at how memory is laid out around our packet:

Memory structure around the buffer overflow

Packets get dropped by the DMA module into a ring buffer made up of 4 slots of 64 bytes each. Every slot starts with a 12-byte header holding DMA metadata, followed by the packet itself, starting from the Link Layer header. Right after the ring buffer sit a number of global variables, including a function pointer. Now that's promising.

The catch is that we don't directly control what gets written out of bounds. What actually ends up there is the XOR of the original values with the keystream. The good news, though, is that we do control what that keystream is made of.

Recipe for overwrite the function pointer

The IV is built as follows: 0x00 || MAC[0..3] || 0x01 || SNO(3) || 7 × 0x00. So we control 3 of its bytes, and we know the other 13. As for the session key, thanks to the earlier vulnerability, we control 8 of its bytes and know the remaining 8. That gives us control over 11 bytes in total.

For the keystream, once XORed in, to overwrite the pointer with the value we want, we need to find a combination of session key and SNO that produces the desired result at the targeted position. The total space of these combinations is huge, 2882^{88} possible values, but we don't need to search all of it to land a match. Since the target value is only 4 bytes (32 bits) wide, each candidate we test has a 1232\frac{1}{2^{32}} chance of hitting exactly the right result. Test enough candidates, and the cumulative odds of finding at least one match climb quickly, reaching high confidence after roughly 2322^{32} attempts, a number far more manageable than the full search space.

We built a script that iterates over candidates drawn from this space until it finds a combination producing the desired result. It gets there in a few minutes of brute forcing.

All that's left is to send over a shellcode for the pointer to point to. The content planted at the address the pointer refers to is a minimal function, written directly in TC32 assembly:

```
0007
c000

<
fn
>
:

7
c000:

6500

tpush

{
lr
}

7
c002:

a000

tmovs

r0
,

#0

7
c004:

9791

9
b1e

tjl

d644

<
mesh_security_enable
>

7
c008:

6
d00

tpop

{
pc
}
```

In C: mesh_security_enable(0);.

Our shellcode is planted in memory using the light-scene mechanism, where each scene provides a raw 8-byte container (made possible thanks to the compromised session key).. This method is only subject to two constraints imposed by the scene_t type and its validation:

- The first byte represents the hypothetical scene's identifier, which must be unique.
- The second byte represents the hypothetical scene's brightness, which must be under 100 (0x64).

By using "empty" assembly instructions, like tnop, in the right spots, we manage to satisfy these constraints while still encoding the useful instructions of our arbitrary code, spread across 2 scenes.

You may have already guessed it, but digging through the SDK's function documentation, we find this:

Telink Mesh documentation in the SDK (vendor functions)

As it happens, this variable is placed at a few strategic spots, like this:

`Security enable` example usage

Well, at this point, the mesh network isn't looking quite so fortified anymore.

## Conclusion

In this analysis, we opened that box, and identified some security vulnerabilities along the way. The main flaw specific to Awox's integration remains the weakness of the LTK, which alone compromises the security of the entire network. As for Telink Mesh's BLE interface, numerous vulnerabilities have been identified, and these are indeed present on the Awox devices we tested. Arbitrary code execution, however, remains conditioned on the memory layout of the targeted firmware; on Awox products specifically, the identified overflow does not lead to such execution. It is nonetheless the BLE interface that stands out as the most critical entry point: beyond the vulnerabilities specific to it, it ultimately allows an attacker to pivot into the mesh network itself.

If you would like to learn more about our security audits and explore how we can help you, get in touch with us!

  /.entry-content
