# os-lab-deadlock-IDTB-110046

## Student Information

- Student ID: IDTB-110046
- Name: Hean Chhanun

## Level 1 – Virtual Vault Provisioning

![Level 1 Screenshot](images/checkpoint1.png)

The `df -h | grep loop` output proves that the virtual image files were successfully attached as loopback devices and mounted as usable file systems. This shows that the vault images behaved like real storage devices in Linux.

## Level 3 – The Local Circular Wait

![Level 3 Screenshot 1](images/checkpoint3.png)

![Level 3 Screenshot 2](images/checkpoint3-2.png)

![Level 3 Screenshot 3](images/checkpoint3-3.png)

The scripts froze because they acquired the two locks in opposite order. `sync_up` held the Alpha lock and waited for the Beta lock, while `sync_down` held the Beta lock and waited for the Alpha lock. This created a circular wait and caused deadlock.

## Level 4 – Site-to-Site Sync (Multiplayer Deadlock)

![Level 4 Player A](images/checkpoint4PlayerA.png)

![Level 4 Player B](images/checkpoint4PlayerB.jpg)

This simulated a distributed denial of service because two separate user accounts on the same server became stuck waiting on each other’s lock files. Neither synchronization process could continue until the users manually interrupted them.

## Level 5 – Global Resource Ordering (The Patch)

![Level 5 Player A](images/checkpoint5PlayerA.jpg)

![Level 5 Player B](images/checkpoint5PlayerB.jpg)

Deadlock was prevented by enforcing a strict global lock order: Alpha must always be locked before Beta. Because both scripts followed the same order, circular wait could no longer occur, and the processes completed safely one after the other.

## Level 6 – Deadlock Recovery (The Timeout Patch)

![Level 6 Screenshot 1](images/checkpoint6-1.png)

![Level 6 Screenshot 2](images/checkpoint6-2.png)

The timeout strategy improved server health by preventing indefinite waiting. Instead of freezing forever when the lock was unavailable, the script waited for a limited time and then aborted cleanly, freeing resources and keeping the terminal responsive.

## Level 7 – Safe Ejection (Teardown)

![Level 7 Screenshot](images/checkpoint7.png)

Proper teardown is critical because mounted loopback devices still consume kernel resources and can cause corruption if removed unsafely. Unmounting the file systems first and then deleting the loop devices ensures system stability and prevents orphaned mounts.
