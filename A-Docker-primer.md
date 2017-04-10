# A Docker Primer

> "[Docker](http://www.docker.io/) is a great tool for creating and managing **lightweight** **isolated** application environments, a.k.a. containers. Docker is a wonderful layer on top of **Linux containers (LXC)**. If you’re not familiar with Linux containers, the easiest way to think of them is like extremely lightweight VMs – they allow Linux operating systems to host other copies of Linux, safely sharing access to resources without the overhead of something like Xen or VirtualBox."
>
> -- <cite> https://ochronus.com/docker-primer-django/ </cite>

## Lightweight

### Almost No Overhead
In fact, it is just a native process (if running on a linux host system):
```bash
docker run -d -p 8000:80 nginx # visit http://localhost:8000/ you will see nginx welcome page
CONTAINER_ID=$(docker ps -lq)
docker top $CONTAINER_ID # Display the running processes of a container
```
We get:
```text
UID                 PID                 PPID                C                   STIME               TTY                 TIME                CMD
root                16205               16188               0                   15:45               ?                   00:00:00            nginx: master process nginx -g daemon off;
syslog              16243               16205               0                   15:45               ?                   00:00:00            nginx: worker process
```
On your own linux system:
```bash
ps aux|grep 16205|grep -v grep; ps aux|grep 16243|grep -v grep
```
```text
root     16205  0.0  0.0  31876  5300 ?        Ss   15:45   0:00 nginx: master process nginx -g daemon off;
syslog   16243  0.0  0.0  32264  2844 ?        S    15:45   0:00 nginx: worker process
```