
## Level 1: Virtual Vault Provisioning

#### Screenshot:

![](./screenshot/level1.png)

#### Explanation:

The df -h | grep loop output confirms that both virtual disk images (vault_alpha.img and vault_beta.img) were successfully attached as loopback devices. They are now mounted and accessible through the filesystem, acting like real storage volumes.

## Level 2 & 3 : The Naive Sync & Local Circular Wait (Deadlock)

#### Screenshot:

![](./screenshot/level3.png)

![](./screenshot/level3.1.png)

#### Explanation:

A deadlock occurred because sync_up locked Alpha first and waited for Beta, while sync_down locked Beta first and waited for Alpha. Both processes held one resource and waited for the other, causing a circular wait and indefinite freezing.

Local Circular Wait (Deadlock)

#### Screenshot : 

##### Alpha (Locked):

![](./screenshot/level4.png)

A deadlock occurred because sync_up locked Alpha first and waited for Beta, while sync_down locked Beta first and waited for Alpha. Both processes held one resource and waited for the other, causing a circular wait and indefinite freezing.

## Level 5: Global Resource Ordering (Patch)

![](./screenshot/level5.1.jpg)
![](./screenshot/level5.2.jpg)

Global resource ordering prevented the deadlock. Both scripts were modified to acquire the Alpha lock before the Beta lock. This broke the circular wait condition, allowing processes to execute sequentially without freezing.

## Level 6: Deadlock Recovery (Timeout Patch)

![](./screenshot/level6.png)

sync_timeout demonstrates deadlock recovery. If the lock cannot be acquired within 5 seconds, the script aborts safely instead of freezing. This ensures that processes do not block indefinitely, maintaining system responsiveness.


## Level 7: Safe Ejection (Teardown)

##### Running the teardown script:

![](./screenshot/level7.1.png)

##### Confirming the loopback devices are removed:

![](./screenshot/level7.png)

The teardown script safely unmounted the virtual filesystems and detached the loopback devices. Proper cleanup prevents resource leakage and potential filesystem corruption, keeping the system stable.