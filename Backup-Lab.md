### Snip VM Setting, including your 2 new disks.
![image](https://github.com/rune-Seregina/sec-250/assets/143445394/278f604b-b52d-4019-b303-da27849851ad)

### QUESTION: What is the Total volume size? _______________
### QUESTION: What is the Max available space? _______________
### QUESTION: Explain why is this the case? _______________
![image](https://github.com/rune-Seregina/sec-250/assets/143445394/3ed8724f-a748-44d2-bf89-2cdbbc262e90) <br></br>
Total volume size: 2.32 GB<br></br>
Max available space: 2.30 GB<br></br>
Explain why this is the case: Striping shares data in blocks across multiple drives. Together, the two disks have a maximum capacity of 2.32 GB. The small discrepancy between the total and available space could be due to the setup required to start backing up data using striping. 

### Snip Disk Management, including all disks. 
![image](https://github.com/rune-Seregina/sec-250/assets/143445394/cbada076-aff4-420d-b6b6-7badbdb3ee17)
### Snip the new file in the new drive.
![image](https://github.com/rune-Seregina/sec-250/assets/143445394/120907c5-a01d-4827-bb1d-d46d0bb73aa4)

### Disk Management’s Lower Pane > Select Disk 2 & make it Offline. QUESTION: What happened to your new file? _______________
![image](https://github.com/rune-Seregina/sec-250/assets/143445394/e9bfb62e-3efb-416e-b63f-88089931a8fe) <br></br>
My file became unavailable alongside Disk 2 being offline.

### In File Explorer, go to your new drive with your new Striped File. QUESTION: What happened to your new folder? Explain why. _______________
![image](https://github.com/rune-Seregina/sec-250/assets/143445394/61f27946-bacb-4bdb-a501-2b689cb554ac) <br></br>
Once the disk was set back online, the directory being held under it was also set back online since it was stored within the disk. 

### QUESTION: What is the Total volume size? _______________
### QUESTION: What is the Max available space? _______________
### QUESTION: Explain why is this the case? _______________
![image](https://github.com/rune-Seregina/sec-250/assets/143445394/582fda18-5a23-4041-ad82-ca164bb12142)<br></br>
Total volume size: 1.16 GB<br></br>
Max available space: 1.14  GB<br></br>
Explain why this is the case: When mirroring, the second disk is an exact copy of the first, meaning the total available space is that of one disk (1.16 GB) because the same data is being copied over to the second one. 

### Snip Disk Management, including all disks
![image](https://github.com/rune-Seregina/sec-250/assets/143445394/d55fc5ae-ff6a-4712-a672-92d33b1e1b29)

### Snip the new file in the new drive.
![image](https://github.com/rune-Seregina/sec-250/assets/143445394/10a0510f-2760-43e4-b89d-6b89e85dc46b)

### Go to your new drive letter with your new Mirrored File. QUESTION: What happened to your new file? Explain why. _______________
![image](https://github.com/rune-Seregina/sec-250/assets/143445394/b3f663d9-ed35-4b24-8c76-8cd1c7d44e43) <br></br>
The file was still there, since the other mirrored disk was still online to backup the location oft he file. 

### Snip Disk Management, including all disks.
![image](https://github.com/rune-Seregina/sec-250/assets/143445394/27454d42-2deb-4e65-ba29-2dcb75ceae5c)

### Snip the “Saving State” with a progress bar. QUESTION: What does this really mean? Why should you truly wait until it is complete? _______________
![image](https://github.com/rune-Seregina/sec-250/assets/143445394/d1ac3d23-10b6-4590-8e1d-4dd96579c47c) <br></br>
The software is making a copy of the VM- including all disks, files, apps, etc. Waiting until this "backup" is complete ensures that nothing is lost when trying to revert to that save state.

### Snip the overview data after your back up is complete.
![image](https://github.com/rune-Seregina/sec-250/assets/143445394/5c4c9ba6-0193-404e-abe5-7cd62600a0d5)

### Snip the backed up file under File History’s restore window.
![image](https://github.com/rune-Seregina/sec-250/assets/143445394/c41391dc-c88f-48af-81b7-7b68e8f580fb)

### Validate the backed up file actually was restored. Yeah, cat memes! 
![image](https://github.com/rune-Seregina/sec-250/assets/143445394/866c59e5-f7f4-4470-b7d8-3b5f122169dc)

### Snip the Snapshot Manager & your snapshots.
![image](https://github.com/rune-Seregina/sec-250/assets/143445394/58ea6cb5-91dd-49fe-9b50-4423f964d83e)

### QUESTION: Was your file there? Explain why, or why not. _______________
![image](https://github.com/rune-Seregina/sec-250/assets/143445394/b1438691-564b-445d-90cc-d13f311ecfe6) <br></br>
After reverting to the mid point save state, the cat picture was gone because it did not exist in the system's directory at the time of the snapshot. 

### QUESTION: What just happened? Are your new hard drives you created there? Explain why, or why not. _______________
![image](https://github.com/rune-Seregina/sec-250/assets/143445394/c40ff95d-49a7-46b1-96a2-214160eb4a75)<br></br>
After reverting to the start point save state, the hard drives were gone because they did not exist in the systems settings at the time of the snapshot. 
