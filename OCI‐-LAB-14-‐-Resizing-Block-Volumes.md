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

At this stage, the operating system may still display the original disk size because it has not yet rescanned the device.

Run the commands provided by OCI, replacing `<device_name>` with the actual device name, such as `sdb`.

```bash
sudo dd iflag=direct if=/dev/<device_name> of=/dev/null count=1
echo "1" | sudo tee /sys/class/block/<device_name>/device/rescan
```

Run `lsblk` again to check the updated disk capacity. The block device should now reflect the increased size, but the partition and logical volume may still show their previous capacities.

## Step 3: Check the Partition Information

To examine the partition table and identify the available space, run:

```bash
sudo parted /dev/sdb print
```

The disk may display approximately 53.7 GB instead of 50 GB because OCI reports capacity in GiB, while the `parted` utility displays sizes using decimal GB units in this context.

The output may show that partition 1 still occupies only the original space. Therefore, the partition must be extended to use the additional capacity.

## Step 4: Extend the Partition

Run the following command to expand partition 1 on `/dev/sdb` into the available unallocated space:

```bash
sudo growpart /dev/sdb 1
```

After the command completes, verify the updated partition size using either of these commands:

```bash
sudo parted /dev/sdb print
lsblk
```

The partition should now reflect the increased capacity of the disk.

## Step 5: Resize the Physical Volume

Since the partition has been expanded, the LVM Physical Volume (PV) must also be updated to recognize the additional space.

Run:

```bash
sudo pvresize /dev/sdb1
```

To confirm the change, execute:

```bash
sudo pvdisplay /dev/sdb1
```

The physical volume should now show its increased size. However, the allocated Physical Extents (PE) may remain unchanged because the newly added capacity has not yet been assigned to the logical volume.

## Step 6: Check the Volume Group

Next, inspect the Volume Group (VG) to determine how much free space is available.

```bash
sudo vgdisplay vg_u01
```

Review the output, particularly the **Free PE / Size** field. For example, if the volume group has 2,560 free extents, those extents represent approximately 10 GiB of available space when each extent is 4 MiB.

This free space can now be allocated to the logical volume.

## Step 7: Extend the Logical Volume

Run the following command to assign all available free space in the volume group to the logical volume:

```bash
sudo lvextend -l +100%FREE /dev/mapper/vg_u01-lv_u01
```

This command increases the logical volume's capacity using the remaining free extents in `vg_u01`.

Verify the change by running:

```bash
lsblk
```

The logical volume should now show the increased size. However, the filesystem may still report its original capacity because it has not yet been expanded.

## Step 8: Expand the Filesystem

To make the additional storage available to the filesystem, run:

```bash
sudo resize2fs /dev/mapper/vg_u01-lv_u01
```

This command expands an ext2, ext3, or ext4 filesystem to use the available space in the logical volume.

**Note:** Use `resize2fs` only if the logical volume contains an ext2/ext3/ext4 filesystem. For XFS, use the appropriate `xfs_growfs` command on the mounted filesystem instead.

## Step 9: Verify the Final Storage Capacity

Finally, run the following commands to confirm that the storage expansion is complete:

```bash
lsblk
df -h
```

- `lsblk` displays the updated disk, partition, and logical volume sizes.
- `df -h` shows the filesystem's total and available storage capacity.

The filesystem should now reflect the additional space provided by the resized OCI block volume.

## Conclusion

Resizing a block volume in OCI requires more than increasing its capacity in the cloud console. The Linux system must also recognize the new disk size, extend the partition and physical volume, allocate the available space to the logical volume, and expand the filesystem.

By completing these steps in the correct order, the Linux instance can use the additional storage without creating a new block volume.

**Important:** Before running the commands, verify your actual disk name, partition number, LVM names, and filesystem type. Back up important data before making storage changes.