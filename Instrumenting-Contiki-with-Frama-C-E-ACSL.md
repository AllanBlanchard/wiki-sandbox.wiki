#  Contiki + E-ACSL

3 examples of Contiki instances have been instrumented with E-ACSL via Frama-C.
More precisely, from the source code of the examples, we run Frama-C and
generate a single file containing the entire instance.

From this file, we use E-ACSL.

We can use Frama-C and the RTE plugin to generate the assertions
related to the absence of runtime errors, and extract into a single 'framac.c'
file that we then transform using the E-ACSL plugin to generate the code
necessary for runtime assertion checking. This last file is compiled using GCC.

Note that we only target the native platform (that is: running the Contiki
instance on top of Linux). Thus, we expect to verify the platform independent
code of Contiki. Note also that this is still experimental so some complex
construct are currently not perfectly handled.

-------------------------------------------
The three different examples are available in the directory:

/examples

Namely, the subdirectories of these examples are:

- hello-world
- coap/coap-example-server
- mqtt-client (needs an E-ACSL patch)

Navigate to these directories using LXTerminal. For each example, the complete
generation of E-ACSL is done by starting the command:

```
$ make eacsl_exec
```

from the corresponding directory. It generates four main output:

- native.parse/framac.c
- native.rte/framac.c
- native.eacsl/framac.c
- native.eacsl_exec

The first one is the complete instance. The second is the annotated instance,
the third is the instance where code annotation have been transformed into C
code, and the last one is the executable of the instrumented instance.

This example needs to be run with `sudo` in order to be able to open an IPv6 tunnel.

# Hello World

The hello-world example loads a pingable IPv6 stack, and regularly prints "Hello
World". To run the example:

```
$ make eacsl_exec
$ sudo ./native.eacsl_exec
```

For each run, the following text should appear:

```
$ sudo ./native.eacsl_exec
opened tun device ``/dev/tun0''
tun0      Link encap:UNSPEC  HWaddr 00-00-00-00-00-00-00-00-00-00-00-00-00-00-00-00  
          inet adr:127.0.1.1  P-t-P:127.0.1.1  Masque:255.255.255.255
          adr inet6: fd00::1/64 Scope:Global
          UP POINTOPOINT RUNNING NOARP MULTICAST  MTU:1500  Metric:1
          Packets reçus:0 erreurs:0 :0 overruns:0 frame:0
          TX packets:0 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 lg file transmission:500 
          Octets reçus:0 (0.0 B) Octets transmis:0 (0.0 B)

[INFO: Main      ] - Routing: RPL Lite
[INFO: Main      ] - Net: tun6
[INFO: Main      ] - MAC: nullmac
[INFO: Main      ] - 802.15.4 PANID: 0xabcd
[INFO: Main      ] - 802.15.4 Default channel: 26
[INFO: Main      ] Node ID: 1800
[INFO: Main      ] Link-layer address: 0102.0304.0506.0708
[INFO: Main      ] Tentative link-local IPv6 address: fe80::302:304:506:708
[INFO: Native    ] Added global IPv6 address fd00::302:304:506:708
```

The `Added global IPv6 address` which is `fd00::302:304:506:708` is then
pingable from another terminal:

```
$ ping fd00::302:304:506:708
PING fd00::302:304:506:708(fd00::302:304:506:708) 56 data bytes
64 bytes from fd00::302:304:506:708: icmp_seq=1 tll=64 time=0.069ms
64 bytes from fd00::302:304:506:708: icmp_seq=2 tll=64 time=0.313ms
64 bytes from fd00::302:304:506:708: icmp_seq=3 tll=64 time=0.077ms
...
```

# CoAP

This example allows to run a CoAP server on which we can ask some requests.
Again, to run the example:

```
$ make eacsl_exec
$ sudo ./eacsl_exec
```

You should get:

```
$ sudo ./native.eacsl_exec
opened tun device ``/dev/tun0''
net.inet.ip.forwarding: 1 -> 1
tun0: flags=8851<UP,POINTOPOINT,RUNNING,SIMPLEX,MULTICAST> mtu 1500
	inet6 fe80::aede:48ff:fe00:1122%tun0 prefixlen 64 optimistic scopeid 0x14 
	inet6 fd00::1 prefixlen 64 tentative 
	nd6 options=201<PERFORMNUD,DAD>
	open (pid 19168)
[INFO: Main      ] Starting Contiki-NG-develop/v4.2-30-g98f35fe09
[INFO: Main      ] - Routing: RPL Lite
[INFO: Main      ] - Net: tun6
[INFO: Main      ] - MAC: nullmac
[INFO: Main      ] - 802.15.4 PANID: 0xabcd
[INFO: Main      ] - 802.15.4 Default channel: 26
[INFO: Main      ] Node ID: 1800
[INFO: Main      ] Link-layer address: 0102.0304.0506.0708
[INFO: Main      ] Tentative link-local IPv6 address: fe80::302:304:506:708
[INFO: Native    ] Added global IPv6 address fd00::302:304:506:708
[INFO: App       ] Starting Erbium Example Server
```

And you should then be able to perform some requests from another terminal:

```
$ coap get coap://[fd00::302:304:506:708]/.well-known/core
(2.05)  </.well-known/core>;ct=40,</test/hello>;title="Hello world: ?len=0..";rt="Text",</debug/mirror>;title="Returns your decoded message";rt="Debug",</test/chunks>;title="Blockwise demo";rt="Data",</test/separate>;title="Separate demo",</test/push>;title="Periodic demo";obs,</test/sub>;title="Sub-resource demo",</test/b1sepb2>;title="Block1 + Separate + Block2 demo"
```

The client outputs the resource content to stdin and the CoAP status code (here `(2.05)`) to `stderr`. You can then try and query other resources listed in `.well-known/core`.

# MQTT

Currently, a bug in E-ACSL prevent us to be able to directly compile the file
built by E-ACSL for this example. However, as fixing the generated source file
is easy, we still provide this example.

Again, the example can be built by running:

```
$ make eacsl_exec
```

in the directory `mqtt-client`. However, for E-ACSL the build will fail due to
two functions calls that are not in the right place. Two temporary variables
will be indicated as undeclared in functions:

- `subscribe_pt`
- `unsubscribe_pt`

To fix this problem of syntax, just move the corresponding calls:

```c
}
__e_acsl_delete_block((void *)(& tmp_N));
```

just before the preceding `}`, to put the call in the right scope. Once it is
done, rerun the make command, it should succeed.

In another terminal, run the command:

```
$ sudo service mosquitto status
```

If the service is not indicated as active, run:

```
$ sudo service mosquitto start
```

Then, from yet another terminal, subscribe to the mosquitto service by running:

```
$ mosquitto_sub -h localhost -t "#"
```

Finally, in the terminal where you built the Contiki mqtt-client, run:

```
$ sudo native.eacsl_exec
```

In the previous terminal, the following messages should start to appear:

```
$ mosquitto_sub -h localhost -t "#"
{"d":{"Platform":"native","Seq #":1,"Uptime (sec)":2004730,"Def Route":"fd00::1","RSSI (dBm)":0}}
{"d":{"Platform":"native","Seq #":2,"Uptime (sec)":2004760,"Def Route":"fd00::1","RSSI (dBm)":0}}
{"d":{"Platform":"native","Seq #":3,"Uptime (sec)":2004790,"Def Route":"fd00::1","RSSI (dBm)":0}}
{"d":{"Platform":"native","Seq #":4,"Uptime (sec)":2004820,"Def Route":"fd00::1","RSSI (dBm)":0}}
```

# Producing new examples (experimental guidelines)

Currently, making new examples runnable on top of Linux is still a bit of work
by hand. Basically, the idea is to extract the different files listed during the
process of compilation and to remove some of them when providing them to
Frama-C.

Basically the compilation process seems
to provide more files (and thus symbols) than needed. While the linker is able
to remove them when no instrumentation is done, it does not succeed when the
instance is instrumented (since these instrumented symbols are now used) and it
asks for other symbols that are not found (since they are not provided). Instead
of providing them, the idea is to remove the files that bring the unneeded
symbols.

The example to instrument must be runnable as native code (which is generally,
but not always) indicated by the documentation of the example on the Contiki
github. For such an example the "process" is the following:

- import an analysis.mk file from another project and adapt it to the new example
- touch files.mk
- make | grep CC > files.mk

This will generate a file with the list of compile files. Modify this file in
order to make it look like the `files.mk` available in the previous examples
directories, that is:

```
SRCFILES := \
	 path/to/file.c \
	 path/to/another/file.c \
	 ...
```

Simple way to do that: search and replace the part "  CC    " with blank and
replace the string ".c" with ".c \". Then remove the different paths related to
the following files:

- atomic.c
- sensors.c
- slip.c
- spi.c
- stack-check.c
- tcp-socket.c

(listed in the file `files_to_remove` in the `examples` folder).

Once these files are remove, the commands:

```
$ make eacsl_exec
```

Should be able to produce the instrumented executable. However, it is not this
procedure is not tested enough to be sure of that today. For example, some 
examples may involve files or options that should also be removed but we have 
not detected so far, or oppositely, these files could be mandatory in some 
examples (as it was for example the case for CoAP).
