Welcome to the IK2200_NAT wiki!



* [Introduction](#Introduction)
* [1. Profiling of NAT performance](#1)
* [2. Brief Summary of Instructions](#2)


<h1 id="Introduction">Introduction</h1>
This wiki contains the brief explanation of our single core NAT system performance test and possible implementation of multi-core NAT system.

<h1 id="1">1. Profiling of NAT performance</h1>

## 1.1 Linux Perf tool
During the profiling stage of our project, we choose the [Perf tool](https://perf.wiki.kernel.org/index.php/Tutorial#Introduction) as our powerful performance counter, the perf tool contains multiple different functions, we apply specifically 3 different functions in our test:

``` perf record -ag -e cycles -o data/name_of_flow.data  -- sleep 100``` 

This command with several parameters has the job to analyze the whole system CPUs performance for 100 seconds, taking CPU cycles event as metrics and keep the extra calling relationship between different stacks/functions. This will reveal the performance bottleneck on certain functions easily.


``` perf record  -C 1 -g -e cycles -o data/name_of_flow.data --call-graph dwarf -- sleep 100 ```

这里的指令是我们与TA见面后我们进行了对上面命令的修改，并再次进行了performance profiling. 与原本对整个系统CPU进行profiling不同的是，这里我们规定了特定的CPU也就是我们运行[click](https://github.com/tbarbette/fastclick)的CPU. 使得整个profiling的效果会更佳，得到的信息也就会更多。 在click脚本运行时指令中有```-c 0x2 ``` 这里0x2是1号CPU核的掩码，故我们这里-C 1.

``` perf report -i data/name_of_flow.data -n --stdio --no-children -s pid ```

After we kept the record as name_of_flow.data we can analyze the CPU utilization status we collect sorted by the process without the child function. For readability, the command counts the percentage of each call stack and then ranks from high to low. 

``` perf top -p pid -e event_name ```

Finally, we could view the real-time performance for the specific event of the certain process.

## 1.2 FlameGraphs
*****Only using the Perf tool won't show our result vividly based on our own test cases*****

As we want to compare the performance of our middle system with and without NAT running in the KVM, so there will be a change trend of our profiling result. In that case, we found a plotting tool named [FlameGraphs](http://www.brendangregg.com/flamegraphs.html), with the help of ```perf script``` to generate the graphs for the system changes as we desired. The whole figure looks like a beating flame, which is the origin of its name. Burning at the tip of the flame is the operation that the CPU is performing, but it should be noted that the color is random and has no special meaning. The vertical indicates the depth of the call stack, and the horizontal indicates the time consumed. Because the call stack is sorted alphabetically in the horizontal direction, and the same call stack will be merged, the larger the width of a grid, the more likely it is to be a bottleneck.

All the plots are stored in ```NAT_IK2200/Profiling Plot/ ```, we carried out 2 separated transport protocols with a different number of flows per set and generated its flamegraphs as the tool provided us.

The command line we use is:

```
perf script -i data/name_of_flow.data | FlameGraph/stackcollapse-perf.pl | FlameGraph/flamegraph.pl > graphs/name_of_flow.svg
```

Conveniently, it's a combined line, 
* for the first part of this command we use ```perf script``` to analyze the perf data and create the collapsed call stack file.
* Then use ```stackcollapse-perf.pl``` in FlameGraphs to collapse the symbols the former file, from folded file to unfolded one.
*  Finally, we generate the flame graph in _.svg_ format.

**SVG** (Scalable Vector Graphics) format of figures is designed as an interactive figure, it has lots of useful functions. For example, it can zoom in/out the whole graph; and with mouse click/fly on a certain box, it will show the function and its percentage of CPU utilization. Here we show the Plot of 50 TCP streams transmitting without/with NAT as an example, you can browse others in our repository:


<p align="center">__50 streams of TCP flow without NAT__</p>


[![tcp](https://rawgit.com/Fy45/NAT_IK2200/master/Profiling_plots/tcp/tcp_50.svg)](https://www.14yhl9t.com/NAT_IK2200/tcp/tcp_50.svg)

<p align="center">__50 streams of TCP flow with NAT__</p>

[![NAT](https://rawgit.com/Fy45/NAT_IK2200/master/Profiling_plots/tcp/nat_tcp_50.svg)](https://www.14yhl9t.com/NAT_IK2200/tcp/nat_tcp_50.svg)


It's obviously to obtain from the graphs that the transmitting process using NAT is taking more of CPU performance than without NAT in the middle.

## 1.3 Differential Plot

As I claimed in the previous section, we want to see the tendency of CPU utilization on different functions for comprehensive analysis. So we introduce the [Differential Flame Graphs](http://www.brendangregg.com/blog/2014-11-09/differential-flame-graphs.html) into our graph analysis.

In the ordinary FlameGraphs, it only indicates the function of the top layer which occupies the largest width. As long as it reached "plateaus", it means that the function may have performance problems.

However, in order to deal with the performance regression problem, it is necessary to continuously switch the contrast between the flamegraph before and after the modification or in different periods and scenes to find out the problem. The red/blue differential flame graphs use two colors to indicate the state, the red indicates the growth, blue indicates attenuation. The principle of coloring is that if the stack frame appears more frequently in ```name_of_flow2. data```, it is marked in red, otherwise, it is marked in blue. The color is filled according to the difference before and after the modification.

In this part, we use the command lines shown below:


```
perf script -i data/name_of_flow.data | FlameGraph/stackcollapse-perf.pl > name_of_flow.folded 
```

and

```
FlameGraph/difffolded.pl -n nat_name_of_flow.folded name_of_flow.folded | FlameGraph/flamegraph.pl --negate > graphs/diff.svg
```

The first line has the same effect as we produce the flamegraph, and the latter one has the meaning of when using the differential flamegraph function for generation, ``` --negate``` is to reverse the color scheme, and transpose of the two .fold files is to based on the pre-modification profile file, and the color of the graph indicates what will happen.

So in this following graph, the width of the figure is as same as the flamegraph when the 50 flows of TCP transmission without NAT. The red boxes are the functions that will increase the usage of CPU while blue boxes functions will decreasing when we have NAT running.

<p align="center">__50 streams of TCP flow Differential FlameGraphs__</p>

[![Differential plot of TCP](https://rawgit.com/Fy45/NAT_IK2200/master/Profiling_plots/diff/diff-tcp-50.svg)](https://www.14yhl9t.com/NAT_IK2200/diff/diff-tcp-50.svg)

[![second](https://rawgit.com/Fy45/NAT_IK2200/master/Profiling_plots/-diff/-diff-tcp-50.svg)](https://www.14yhl9t.com/NAT_IK2200/diff/-diff-tcp-50.svg)


The second differential flame graph has a different meaning since the situation of we performed NAT or not has different functions in the script. The second flame graph was produced by 
```
FlameGraph/difffolded.pl -n name_of_flow.folded nat_name_of_flow.folded | FlameGraph/flamegraph.pl > graphs/diff.svg
```
And the width is based on the modified profile file, i.e. system with NAT and the color indicates that it has occurred.

<h1 id="2">2. Brief Summary of Instructions</h1>

首先需要ssh进入自己local的VM，此时VM配置了三个网卡，其中一个是与外界通信的网关，型号：‘e1000’

但是为了可以增加flow和本身的发包速率，并且支持多队列以便测试bottleneck performance，我们将左右两端网卡改为型号‘vmxnet3’

需要一些配置时间和过程，本人mac OS Mojave版本系统，虚拟机VMware Fusion，安装Ubuntu 16.04

（安装vmware tools——更改.vmx文件其中配置 virtualdev=‘vmxnet3‘——配置vmxnet3网卡多队列模式）

参考以下链接：

https://kb.vmware.com/s/article/1022525?docid=1014522

https://kb.vmware.com/articleview?docid=2020567&lang=zh_CN

更改之后可以使用```ethtool```检查， 具体指令：

```
ethtool -i ens160/192(根据自己设备号改动）
ethtool -S ens160/192

```
## 2.1 NAT VM

配置好我们的VM之后进行NAT的单独配置：


```
sudo ifconfig ens160/192 down
sudo -s
cd ~
cd /root/dpdk-stable-17.11.4/usertools
./dpdk-setup.sh
14-17-20-22-23-23-22-34(27 check)

```



```
接下来我们需要编译fastclick,使其与DPDK相配置：
cd /home/fanyuan/NAT_c/fastclick/
```
```
./configure --enable-multithread --disable-linuxmodule --enable-intel-cpu --enable-user-multithread --verbose CFLAGS="-g -O1" CXXFLAGS="-g -std=gnu++11 -O1" --disable-dynamic-linking --enable-poll --enable-bound-port-transfer --enable-dpdk --enable-batch --with-netmap=no --enable-zerocopy --enable-dpdk-pool --disable-dpdk-packet

```

这里很重要！！

-O1 是特殊para 用于system profiling更加精准

-O3 是进行收发包时click的特定配置

意义？

```

make && make install
cd /home/fanyuan/NAT_c/click_config
click --dpdk -c 0x2 -n 1 -- single-core-NAT/dpdk-forwarding (single core setup) 
```

```
此处为click脚本中相应需要改动的IP地址以及其mac地址：

left_interface     192.168.104.128    00:0c:29:17:ec:a2
right_interface    172.16.216.128     00:0c:29:17:ec:ac


```
## 2.2 Generator/Sink VM
在我们之前的拓扑中![old topology](https://github.com/Fy45/NAT_IK2200/blob/master/topology_old.jpeg)
整个network是由三个部分组成的，分别是generator，NAT和sink。 NAT两端的机器分别作用于发包和收包，所以在这个阶段我们需要配置路由表使其网络连通，

```
ifconfig (to see the IP and mac address)
sudo ip route add 172.16.216.0/24 dev ens38 via 192.168.104.128
sudo ip route add 192.168.104.0/24 dev ens39 via 172.16.216.128

```
这里我们将对方的地址网段加入我们路由表中并且让所有的traffic通过ens38/39的网卡
后面的via所标注的IP地址则为NAT机器上与我们本身相连的网卡地址。

在测试NAT的过程中，为了加速整个过程同时很好的caputure问题所在，我们使用了DPDK的辅助，在DPDK开启的过程中，NAT机器上与其bind的网卡会相应的消失从而失去ip地址，但实际上这个网址还以一种伪ip的形式存在，以供generator和sink连通存在。

![new topology](https://github.com/Fy45/NAT_IK2200/blob/master/topology.png)

然而在我们修改了拓扑图使得generator与sink存在于一台虚拟机上时（目的是为了使用[Trex](https://trex-tgn.cisco.com/trex/doc/trex_manual.html#_introduction)作为发包工具,后面有安装使用过程），因为拓扑变得简单，所以也就不存在配置路由表的过程。

### Trex安装及使用
```
To install trex v2.43

mkdir trex && cd trex 
wget --no-cache http://trex-tgn.cisco.com/trex/release/v2.43.tar.gz 
tar -zxvf v2.43.tar.gz

```
进入trex文件夹后我们需要进行环境的基本配置，在这里就能基本了解trex的工作原理

```
nano v2.43/cfg/simple_cfg.yaml 
(modify it according to your vm address)

e.g.
- port_limit      : 2   #端口数量限制
  version         : 2   #trex版本

  interfaces    : ["03:00.0","0b:00.0"]
  port_info       :  
          - ip         : 172.16.216.130   #本端ens虚接口地址
            default_gw : 172.16.216.128   #对端DUT接口地址
          - ip         : 192.168.104.131
            default_gw : 192.168.104.128
 
sudo cp cfg/simple_cfg.yaml /etc/trex_cfg.yaml
```
参考是我local 虚拟机上的配置，DUT我至今没有完全理解其主要作用，但在配置文件中他担当了发包下一跳端口的地址，也就是我们NAT上与其相对应的IP。
In Trex Manual doc, you can find more command to fit your requirements. [Trex Manual Book](https://trex-tgn.cisco.com/trex/doc/trex_book.pdf)

```
sudo ./t-rex-64 -i (start the server)
sudo ./trex-console
start -f testyaml/conf/xxxx.yaml -p 0 -d 100 （both TCP&UDP flow）
stop

```
如果出现关闭进程问题记得进行```ps -e```检查并且 ```kill -9 -pid```关闭, Trex本身还带有GUI界面，使用感受很流畅，但是出于我们此次project收集数据的考虑，这里我们还是使用了console。

***
To be continued...