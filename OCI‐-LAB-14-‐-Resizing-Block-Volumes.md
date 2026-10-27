# Resize Block Volumes in OCI

In Oracle Cloud Infrastructure (OCI), an existing block volume cannot be directly reduced in size. Therefore, resizing a block volume generally involves increasing its storage capacity.

OCI manages Compute Shapes and Block Storage separately, so selecting a Flex Shape is not a requirement for resizing a block volume.

The resizing process involves two stages: first, increasing the volume size in the OCI Console, and then updating the disk configuration inside the Linux instance using PuTTY. This includes rescanning the disk, extending the partition, resizing the physical volume, allocating free space to the logical volume, and expanding the filesystem.

## Step 1: Increase the Block Volume Size in OCI

Log in to the OCI Console and navigate to the block volume you want to expand.

**Navigation path:**

`Navigation Menu → Storage → Block Volumes`

<img width="911" height="606" alt="image" src="https://github.com/user-attachments/assets/53b7e6ba-5bcb-4f0a-99f5-25ae22171769" />

Select the required block volume, such as `bastion-blockvolume`, and click **Edit**.

<img width="1246" height="430" alt="image" src="https://github.com/user-attachments/assets/519475bb-abc8-436f-8001-203e31a154a9" />

On the Edit Block Volume page, enter the increased storage capacity from 50 GB to 60 GB and click **Update**.

<img width="1197" height="595" alt="image" src="https://github.com/user-attachments/assets/f360dea0-174f-422b-8705-b95b64065484" />

After the update, OCI displays a notification containing commands to rescan the disk. Copy these commands for use in the Linux instance.

<img width="597" height="356" alt="image" src="https://github.com/user-attachments/assets/edb45754-afbd-4304-aa56-f350dd3d7b22" />

## Step 2: Rescan the Disk in PuTTY

Connect to your Linux instance using PuTTY and run the following command to inspect the attached storage devices:

```bash
lsblk
```
<img width="761" height="301" alt="image" src="https://github.com/user-attachments/assets/49302d09-8133-4910-949a-621296ed162a" />

At this stage, the operating system may still display the original disk size because it has not yet rescanned the device.

Run the commands provided by OCI, replacing `<device_name>` with the actual device name, such as `sdb`.

* Enter the first part of the command.

```bash
sudo dd iflag=direct if=/dev/sdb of=/dev/null count=1
```
<img width="982" height="137" alt="image" src="https://github.com/user-attachments/assets/46b0208c-481e-4f2c-aa4d-b1723b58aca3" />

* Enter the second part of the command.

```bash
echo "1" | sudo tee /sys/class/block/sdb/device/rescan
```
<img width="993" height="83" alt="image" src="https://github.com/user-attachments/assets/715b3846-6e6f-4e2e-bd21-11cae0f7501e" />

Run `lsblk` again to check the updated disk capacity. The block device should now reflect the increased size, but the partition and logical volume may still show their previous capacities.

<img width="733" height="293" alt="image" src="https://github.com/user-attachments/assets/2063bb76-c288-4cde-a7d7-14181e2b80e8" />

## Step 3: Check the Partition Information

To examine the partition table and identify the available space, run:

```bash
sudo parted /dev/sdb print
```
<img width="827" height="277" alt="image" src="https://github.com/user-attachments/assets/68a0a317-a472-43ee-a2e9-a625ff65e822" />

The disk may display approximately 53.7 GB instead of 50 GB because OCI reports capacity in GiB, while the `parted` utility displays sizes using decimal GB units in this context.

The output may show that partition 1 still occupies only the original space. Therefore, the partition must be extended to use the additional capacity.

## Step 4: Increase the Partition

Run the following command to expand partition 1 on `/dev/sdb` into the available unallocated space:

```bash
sudo growpart /dev/sdb 1
```
<img width="1285" height="97" alt="image" src="https://github.com/user-attachments/assets/d6b6462c-b438-42de-802f-9dc0f9c38fca" />

After the command completes, verify the updated partition size using either of these commands:

```bash
sudo parted /dev/sdb print
lsblk
```
<img width="867" height="270" alt="image" src="https://github.com/user-attachments/assets/9063aad1-ed84-492b-b0e2-90d68c4a6e63" />

<img width="753" height="302" alt="image" src="https://github.com/user-attachments/assets/663d7218-56f0-44b8-8322-80ad96dd674b" />

The partition should now reflect the increased capacity of the disk.

## Step 5: Resize the Physical Volume

Since the partition has been expanded, the LVM Physical Volume (PV) must also be updated to recognize the additional space.

Run:

```bash
sudo pvresize /dev/sdb1
```
<img width="987" height="105" alt="image" src="https://github.com/user-attachments/assets/e4af8385-9118-49f7-adb4-b24135eace73" />

To confirm the change, execute:

```bash
sudo pvdisplay /dev/sdb1
```
<img width="897" height="322" alt="image" src="https://github.com/user-attachments/assets/e0ac4598-9195-42e1-9124-0f653114952a" />

The physical volume should now show its increased size. However, the allocated Physical Extents (PE) may remain unchanged because the newly added capacity has not yet been assigned to the logical volume.

## Step 6: Check the Volume Group

Next, inspect the Volume Group (VG) to determine how much free space is available.

```bash
sudo vgdisplay vg_u01
```
<img width="880" height="566" alt="image" src="https://github.com/user-attachments/assets/d1615c74-711b-4976-8c0b-f962b23b316f" />

Review the output, particularly the **Free PE / Size** field. For example, if the volume group has 2,560 free extents, those extents represent approximately 10 GiB of available space when each extent is 4 MiB.

This free space can now be allocated to the logical volume.

## Step 7: Increase the Logical Volume

Run the following command to assign all available free space in the volume group to the logical volume:

```bash
sudo lvextend -l +100%FREE /dev/mapper/vg_u01-lv_u01
```
<img width="1420" height="120" alt="image" src="https://github.com/user-attachments/assets/036d24a3-c456-4add-90fb-6560728d9e3f" />

This command increases the logical volume's capacity using the remaining free extents in `vg_u01`.

Verify the change by running:

```bash
lsblk
```
<img width="721" height="300" alt="image" src="https://github.com/user-attachments/assets/be274f39-4f8d-4423-a933-5ddbe6a99cb7" />

The logical volume should now show the increased size. However, the filesystem may still report its original capacity because it has not yet been expanded.

## Step 8: Expand the Filesystem

To make the additional storage available to the filesystem, run:

```bash
sudo resize2fs /dev/mapper/vg_u01-lv_u01
```
<img width="1126" height="181" alt="image" src="https://github.com/user-attachments/assets/2acc5eac-eeb5-4a14-9910-7ccf67b2dbd8" />

This command expands an ext2, ext3, or ext4 filesystem to use the available space in the logical volume.

**Note:** Use `resize2fs` only if the logical volume contains an ext2/ext3/ext4 filesystem. For XFS, use the appropriate `xfs_growfs` command on the mounted filesystem instead.

## Step 9: Verify the Final Storage Capacity

Finally, run the following commands to confirm that the storage expansion is complete:

```bash
lsblk
df -h
```
- `lsblk` displays the updated disk, partition, and logical volume sizes.

<img width="777" height="310" alt="image" src="https://github.com/user-attachments/assets/88f887e0-2fcd-4d78-8514-b8c490af949c" />

- `df -h` shows the filesystem's total and available storage capacity.

<img width="1017" height="352" alt="image" src="https://github.com/user-attachments/assets/696b2f53-2bdb-4d94-a8a5-9413aa3cc8b8" />

The filesystem should now reflect the additional space provided by the resized OCI block volume.

## Conclusion

Resizing a block volume in OCI requires more than increasing its capacity in the cloud console. The Linux system must also recognize the new disk size, extend the partition and physical volume, allocate the available space to the logical volume, and expand the filesystem.

By completing these steps in the correct order, the Linux instance can use the additional storage without creating a new block volume.

**Important:** Before running the commands, verify your actual disk name, partition number, LVM names, and filesystem type. Back up important data before making storage changes.