## Overview

In the previous lab, we attached a block volume to an OCI compute instance through the OCI Console and connected it to the Linux server using the iSCSI Connect commands in PuTTY.

In this lab, we will safely disconnect and detach that block volume from the instance. Before detaching, we must ensure that no applications are accessing the volume. We then unmount the filesystem, update `/etc/fstab` to prevent automatic mounting, execute the iSCSI Disconnect commands, verify the disconnection, and finally detach the volume from the OCI Console.

<img width="978" height="482" alt="image" src="https://github.com/user-attachments/assets/328b5d1d-6c5f-4cfd-96e3-ea5d101d1ea7" />

## Step 1: Check and Unmount the Block Volume

Before starting the detachment process, check the current disk and filesystem information. This helps us compare the system configuration before and after unmounting the volume.

Run the following commands in PuTTY:

```bash
lsblk
df -h
```
<img width="783" height="298" alt="image" src="https://github.com/user-attachments/assets/d597b76e-4af4-40ab-a684-d0fc4ce86ad9" />
<img width="1010" height="361" alt="image" src="https://github.com/user-attachments/assets/3c52abea-2e69-4c71-ab71-48ab5bda413a" />

Here, `lsblk` displays the attached disks and their partitions, while `df -h` shows the mounted filesystems and their storage usage.

Make sure no running application or process is using the volume. Once it is safe to proceed, unmount the filesystem from `/u01`:

```bash
sudo umount /u01
```
<img width="657" height="50" alt="image" src="https://github.com/user-attachments/assets/c9feb35e-142f-4eb3-9628-0a7c7c95718c" />

After unmounting, execute the commands again to confirm that `/u01` is no longer mounted.

```bash
lsblk
df -h
```
<img width="765" height="286" alt="image" src="https://github.com/user-attachments/assets/aac7ad54-5612-49c7-8b5d-b97579d3e2fe" />
<img width="1006" height="313" alt="image" src="https://github.com/user-attachments/assets/cbc5b2de-9d83-42f6-9ff7-6dddc63e0026" />

## Step 2: Update the `/etc/fstab` File

The `/etc/fstab` file contains configuration entries for filesystems that should be mounted automatically during system startup.

If the detached volume has an entry in this file, Linux may attempt to mount it again. Therefore, we need to disable or remove the entry associated with this block volume.

Open the file using the `vi` editor:

```bash
sudo vi /etc/fstab
```
Locate the line corresponding to the block volume mounted at `/u01`.

<img width="1432" height="787" alt="image" src="https://github.com/user-attachments/assets/6f56f665-e517-4ac0-8408-f66d26dcde8d" />

Way to handle this entry:

- **Remove the entry:** Delete the specific line associated with the volume.

<img width="1450" height="785" alt="image" src="https://github.com/user-attachments/assets/fa0a3c0c-c913-4348-ab55-a8002a26a6bb" />

Commenting out the entry is generally preferable because it preserves the original configuration for future reference.

Save the changes and exit the editor. Make sure you modify only the entry belonging to the volume you intend to detach.

## Step 3: Disconnect the iSCSI Session

After unmounting the filesystem and updating `/etc/fstab`, disconnect the volume's iSCSI session.

When the block volume was attached through the OCI Console, OCI provided iSCSI Connect commands. Use the corresponding **Disconnect** commands for your volume.

The commands generally follow this format:

```bash
sudo iscsiadm -m node -T iqn.2015-12.com.oracleiaas:b6c832b0-d1c7-4cd8-acc7-19bae9e8b6ca -p 169.254.2.2:3260 -u
sudo iscsiadm -m node -o delete -T iqn.2015-12.com.oracleiaas:b6c832b0-d1c7-4cd8-acc7-19bae9e8b6ca -p 169.254.2.2:3260
```
- The first command logs out of the iSCSI target.
- The second command removes the saved iSCSI node record from the system.

<img width="1026" height="227" alt="image" src="https://github.com/user-attachments/assets/c7b60ee6-9cba-477b-8e08-3100d609d288" />

Use the exact Disconnect commands supplied by OCI for your volume, and confirm that the commands complete successfully.

## Step 4: Verify the Disconnection

After executing the iSCSI Disconnect commands, check the disk information again:

```bash
lsblk
```
<img width="970" height="282" alt="image" src="https://github.com/user-attachments/assets/85a1f7e1-7843-4638-9fe4-79136d8d85a8" />

Review the output to confirm that the volume is no longer presented to the instance through the disconnected iSCSI session.

The filesystem should already be unmounted, and its entry should no longer be active in `/etc/fstab`.

## Step 5: Detach the Block Volume Through the OCI Console

Once the Linux-side cleanup is complete, perform the final detachment operation in the OCI Console.

Follow this navigation path:

**Navigation Menu → Compute → Instances → Select your instance → Storage**

For example, select `hub-server1` if that is the instance you are using.

<img width="1220" height="553" alt="image" src="https://github.com/user-attachments/assets/9173064f-9933-4738-9be1-3fed1eeab584" />

Under the **Attached block volumes** section:

* Right-click on the 3 dots and click to detach. Then Wait for the detachment process to complete.

<img width="1002" height="336" alt="image" src="https://github.com/user-attachments/assets/21813794-ded6-4aba-b914-c9084e386962" />
<img width="1241" height="422" alt="image" src="https://github.com/user-attachments/assets/aba60c08-0f43-4b5d-835b-1ba0b29be18b" />
Make sure you select the correct volume before confirming the operation.

* After detaching the volume, you can find it through- Navigation Menu → Storage → Block Volume

<img width="821" height="486" alt="image" src="https://github.com/user-attachments/assets/09b12655-e565-4bed-815e-3c4dbf2b06d9" />
<img width="1014" height="390" alt="image" src="https://github.com/user-attachments/assets/0ac33ed6-c07f-4a0d-b40d-f9d5c17bd51b" />

## Conclusion

Detaching a block volume in OCI requires preparation inside the Linux instance followed by the final operation in the OCI Console. First, we stop using the volume and unmount its filesystem. Next, we update `/etc/fstab` and disconnect the iSCSI session through PuTTY. Finally, we detach the volume from the compute instance using the OCI Console.

Following this sequence helps prevent filesystem access issues and avoids leaving outdated mount configurations on the server.

**Important:** Never detach a volume while applications are actively using it. Verify the mount point, iSCSI target details, and volume identity before running commands or confirming detachment.