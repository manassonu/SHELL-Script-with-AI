Create a shell script where the script should analyze the health of virtual machine based on CPU memory and diskspace if any of these three things are less than 60 percent utilized the script declares the state of VM as healthy where as if any of these parameters are more than 50 percent then the script declares health as unhealthy 
Also the script should support command line argument named "explain" when passed the script should explain reason for the health status  along with printing the health status.

Target virtual machine are always ubuntu 



root@ip-172-31-88-114:~# vi vm_health_check.sh
root@ip-172-31-88-114:~# chmod 777 vm_health_check.sh
root@ip-172-31-88-114:~# ./vm_health_check.sh
VM Health Status: Healthy
root@ip-172-31-88-114:~# ./vm_health_check.sh explain
(standard_in) 1: syntax error
./vm_health_check.sh: line 9: printf: : invalid number
VM Health Status: Healthy
All monitored resources are within healthy limits:
- CPU usage: 0%
- Memory usage: 32%
- Disk usage: 31%
root@ip-172-31-88-114:~# 
