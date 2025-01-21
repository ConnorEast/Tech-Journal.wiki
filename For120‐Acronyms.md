<!DOCTYPE html> 
<html>
<head></head>
<body>
<h1>Forensics Definitions </h1>
<h3>Acronym Definitions</h3>
<ul>
<li>SATA [Serial Advanced Technology Attachment]:</li>
<li>PATA [Parallel Advanced Technology Attachment]:</li>
<li>IDE [Integrated Developmnent Enviornment]:</li>
<li>SCSI [Small Computer System Interface]: storage based on Molex Power</li>
<li>HDD [Hard Drive Disk]: A non-volatile data storage disk.</li>
<li>LBA [Logical Block Analysis]: A linear addressing scheme to locate data blocks</li>
<li>ECC [Error Correcting Code]: An encoding </li>
<li>NVME = A small SSD which can be connected to the motherboard </li>
<li>SSD [Solid state drives] = Storage chips mounted/soldered to a circuit board (use SATA) </li>
<li>NAND [NOT AND] Flash= A non-volatile memory</li>
<li>HPA [Host Protected Area]: A reserved area on a hard disk drive </li>
<li>DCO [Device Configuration Overlay]: A hidden area on a hard disk drive </li>
<li>dd/Raw: the original format for forensic imaging.  This does not contain addition metadata and is a bit-by-bit copy. The images themselves should match the data source when hashed</li>
<li>E01 [Encase EWF]: Proprietary format from EnCase, supports metadata, compression, encryption, hashing, and split files.</li>
<li>FTK SMART: Proprietary format of AccessData. A image format which allows for metadata, compression, encryption, hashing and split files
</li>
<li>AFF [Advanced Forensic Format]: AFF images include all of the expected features of a forensic format + encryption. Open source and extensible file format.</li>
<li></li>


</ul>
<h3>Terminology</h3>
<table> 
<tr><th>Term</th><th>Definition</th></tr>
<tr><td>Cylinder:</td><td>a group of tracks in a hard drive that can be accessed at the same time by the read/write head. Cylinder = total number of tracks.</td></tr>
<tr><td>Heads:</td><td>the number of sides according to platter type</td></tr>
<tr><td>Sector:</td><td>How much data can be stored [1 sector = 512Bytes] Typically sectors have an ID, A Synchronization Field and a ECC. Sectors can become damaged due to Excessive Rewrites, Viruses, or Sudden voltage surges</td></tr>
<tr><td>Track:</td><td>Tracks are numbered from 0 and start on the outside of the platter.</td></tr>
<tr><td>Blocks</td><td>a section of storage in an SSD [1 megabyte].</td></tr>
<tr><td>Cage</td><td>a chain of blocks </td></tr>
<tr><td>Section</td><td> a group of Cages which equal 512 bytes</td></tr>
<tr><td>Stale:</td><td>A sector which has been blocked for rewriting</td></tr>
<tr><td>Unparticipation:</td><td>An area which has not been formatted to hold data</td></tr>
<tr><td>Partition:</td><td>An area which is formatted and active to hold data</td></tr>
<tr><td>Evidence container:</td><td> A term referring to forensic file formats</td></tr>
</table>


<h1> Equations: </h1>
<table><tr><td>Capacity = Cylinder * Head * Sector_Size</td></tr>

</table>










</body>
</html>