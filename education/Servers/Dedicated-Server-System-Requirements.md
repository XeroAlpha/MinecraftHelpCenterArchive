---
title: Dedicated Server System Requirements
date: 2026-03-05T17:30:26Z
updated: 2026-12-16T21:47:43Z
categories: Servers
link: https://edusupport.minecraft.net/hc/en-us/articles/46913335157140-Dedicated-Server-System-Requirements
hash:
  h_01KNQEZ0PJPM4YZY09GPR9V7JN: additional-resources
---

Our minimum operating system and hardware requirements for Dedicated Servers are:

<figure class="wysiwyg-table" style="width: 100%;">
<table class="wysiwyg-table-resized" style="margin-left: 0px; margin-right: auto;">
<colgroup>
<col style="width: 35%" />
<col style="width: 65%" />
</colgroup>
<tbody>
<tr>
<td><strong>Operating System</strong></td>
<td><p>A 64-bit version of: </p>
<ul>
<li>Windows 11 (any version)</li>
<li>Windows 10 (1703 or later)</li>
<li>Windows Server (2016 or later)</li>
<li>Ubuntu (18.04 or later)
<ul>
<li>Other Linux Distributions are <strong>not officially supported -</strong> Use at your own risk. </li>
</ul></li>
</ul></td>
</tr>
<tr>
<td><strong>CPU</strong></td>
<td>64-bit Intel or AMD CPU with at least 2 or more cores. </td>
</tr>
<tr>
<td><strong>RAM</strong></td>
<td>1GB or more. </td>
</tr>
<tr>
<td><strong>Software</strong> <strong>Requirements</strong> <strong>(Windows</strong> <strong>Only)</strong></td>
<td><p>The Microsoft Visual C++ Redistributable (x64) must be installed on Windows devices hosting a Dedicated Server. If it is not already installed, you can download it using the link below.</p>
<ul>
<li><p><a href="https://aka.ms/vc14/vc_redist.x64.exe">Download Microsoft Visual C++ Redistributable (x64)</a></p></li>
</ul></td>
</tr>
</tbody>
</table>
</figure>

> **Tips: **\
> The specs above are for a small server with a couple of players - You'll want to scale these specifications up as you increase your player count. 
>
> 32-Bit Operating Systems are **not** supported. 

\
**Do I need a computer with server-grade hardware to run a Minecraft Education server? **\
No. You can run the server software on any machine as long as it meets our system requirements! Bear in mind, however, that other tasks running on your host device may impact performance.

**Can I run Dedicated Servers inside of Virtual Machines (VMs)? **\
Yes! Unlike the Minecraft Education client, running Dedicated Servers inside of Virtual Machines is supported, and even recommended. The VM provider you use (such as Hyper-V, VMWare, etc.) is up to you. You can also host the server in the cloud using a VPS (Virtual Private Server) Provider such as Microsoft Azure, Amazon Web Services, or otherwise. Just be sure that your VM or VPS has network connectivity, has the hardware requirements stated above, and is setup to allow external connections. Our team cannot support issues with your Virtual Machine itself. 

**Do I have to run my server in a cloud environment?**\
No! You can run Minecraft Education servers locally on your existing hardware as long as your machine meets the above specifications and you've opened the proper ports on your local network. 

 

#### Additional Resources

You can find the System Requirements for the Minecraft Education Client here: [System Requirements](../Get-Started/System-Requirements.md)

You can learn more about Dedicated Servers here: [Dedicated Server FAQ](./Dedicated-Server-FAQ.md)
