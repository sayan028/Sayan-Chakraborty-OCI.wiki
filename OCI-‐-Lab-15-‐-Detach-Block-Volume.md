## Overview

In the previous lab, we attached a block volume to an OCI compute instance through the OCI Console and connected it to the Linux server using the iSCSI Connect commands in PuTTY.

In this lab, we will safely disconnect and detach that block volume from the instance. Before detaching, we must ensure that no applications are accessing the volume. We then unmount the filesystem, update `/etc/fstab` to prevent automatic mounting, execute the iSCSI Disconnect commands, verify the disconnection, and finally detach the volume from the OCI Console.

## Step 1: Check and Unmount the Block Volume

Before starting the detachment process, check the current disk and filesystem information. This helps us compare the system configuration before and after unmounting the volume.

Run the following commands in PuTTY:

```bash
lsblk
df -h
```

Here, `lsblk` displays the attached disks and their partitions, while `df -h` shows the mounted filesystems and their storage usage.

Make sure no running application or process is using the volume. Once it is safe to proceed, unmount the filesystem from `/u01`:

```bash
sudo umount /u01
```

After unmounting, execute the commands again to confirm that `/u01` is no longer mounted.

```bash
lsblk
df -h
```

## Step 2: Update the `/etc/fstab` File

The `/etc/fstab` file contains configuration entries for filesystems that should be mounted automatically during system startup.

If the detached volume has an entry in this file, Linux may attempt to mount it again. Therefore, we need to disable or remove the entry associated with this block volume.

Open the file using the `vi` editor:

```bash
sudo vi /etc/fstab
```

Locate the line corresponding to the block volume mounted at `/u01`.

There are two ways to handle this entry:

- **Comment out the entry:** Add `#` at the beginning of the relevant line to prevent Linux from processing it.
- **Remove the entry:** Delete the specific line associated with the volume.

Commenting out the entry is generally preferable because it preserves the original configuration for future reference.

Save the changes and exit the editor. Make sure you modify only the entry belonging to the volume you intend to detach.

## Step 3: Disconnect the iSCSI Session

After unmounting the filesystem and updating `/etc/fstab`, disconnect the volume's iSCSI session.

When the block volume was attached through the OCI Console, OCI provided iSCSI Connect commands. Use the corresponding **Disconnect** commands for your volume.

The commands generally follow this format:

```bash
sudo iscsiadm -m node -T <target_iqn> -p <portal_ip>:3260 -u
sudo iscsiadm -m node -o delete -T <target_iqn> -p <portal_ip>:3260
```

Replace `<target_iqn>` and `<portal_ip>` with the actual values associated with your block volume.

- The first command logs out of the iSCSI target.
- The second command removes the saved iSCSI node record from the system.

Use the exact Disconnect commands supplied by OCI for your volume, and confirm that the commands complete successfully.

## Step 4: Verify the Disconnection

After executing the iSCSI Disconnect commands, check the disk information again:

```bash
lsblk
```

Review the output to confirm that the volume is no longer presented to the instance through the disconnected iSCSI session.

The filesystem should already be unmounted, and its entry should no longer be active in `/etc/fstab`.

## Step 5: Detach the Block Volume Through the OCI Console

Once the Linux-side cleanup is complete, perform the final detachment operation in the OCI Console.

Follow this navigation path:

**Navigation Menu → Compute → Instances → Select your instance → Storage**

For example, select `bastion-server1` if that is the instance you are using.

Under the **Attached block volumes** section:

1. Locate the block volume you want to detach.
2. Open its **Actions** menu.
3. Select **Detach volume**.
4. Confirm the operation if prompted.
5. Wait for the detachment process to complete.

Make sure you select the correct volume before confirming the operation.

## Conclusion

Detaching a block volume in OCI requires preparation inside the Linux instance followed by the final operation in the OCI Console. First, we stop using the volume and unmount its filesystem. Next, we update `/etc/fstab` and disconnect the iSCSI session through PuTTY. Finally, we detach the volume from the compute instance using the OCI Console.

Following this sequence helps prevent filesystem access issues and avoids leaving outdated mount configurations on the server.

**Important:** Never detach a volume while applications are actively using it. Verify the mount point, iSCSI target details, and volume identity before running commands or confirming detachment.