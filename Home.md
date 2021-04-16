Welcome to the SELinux wiki!

### **Agenda :**
* SELinux History
* Mandatory access control (MAC)
* DAC vs MAC
* LSM - SELinux
* Policies Scope
* Labeling and Type-Enforcement
* SELinux vs RSBAC
* Example
* Conclusion

1 _* SELinux History_

Created by the United States National Security Agency (NSA) as set of patches to the Linux Kernel using Linux Security (LSM).
Released by the NSA under the GNU General Public License (GPL) in 2000.
Adopted by the upstream Linux Kernel in 2003.

2 _* Mandatory access control (MAC)_

Mandatory access control (MAC):
SELinux is an example of a Mandatory Access Control system for Linux.
DAC vs. MACHistorically, Linux and Unix systems have used Discretionary Access Control (DAC).
Ownership (user, group, and other) plus permissions.
Users have the ability (discretion) to change permissions on their own files. A user can ‘chmod +rwx’ his or her home directory, and nothing will stop them. Nothing will prevent other users or processes from accessing the contents of his home directory.
The root user is omnipotent.
On a MAC system, there is policy which is  administratively set and fixed.
Even if you change the DAC settings on your home directory, if there is a policy in place which prevents another user or process from accessing it, you’re generally safe!

3 ### _* DAC vs MAC_


