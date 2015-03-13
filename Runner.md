# Documentation for the Runner tool.

## Deployment

The deployment process of a distributed application is straightforward.
We simply start MINHA with the application's main classes as arguments.
The following command line starts a simple echo client/server pair:

	$ java -cp lib/asm-all-4.0.jar:build/minha.jar pt.minha.tools.Runner \
	    examples.net.socket.EchoServer 5000, \
	    -d=1 examples.net.socket.EchoClient 10.0.0.1 5000

In this example two virtual JVMs are started. The first runs on a 
simulated node with the 10.0.0.1 IP address and executes EchoServer with
listener port argument. The second runs on a node with the 10.0.0.2 IP 
address the EchoClient class, receiving the server's address and port as 
command line arguments.

Note that both EchoServer and EchoClient are standard Java programs making
use of the standard API and run also directly on unmodified JVMs. For 
instance, to achieve the same effect without MINHA, one would run the 
following on a real host with address 10.0.0.1:

	$ java -cp build/minha.jar examples.net.socket.EchoServer 5000

and the following on a second real host:

	$ java -cp build/minha.jar examples.net.socket.EchoClient 10.0.0.1 5000

## Global Options

It is possible to limit the simulation time using the flag "simulationTime"
in seconds:

	$ java -DsimulationTime=X ...


To configure the network, use the example configuration file on folder conf, 
that contains a sample configuration for a Gigabit network. The folder on
which the network configuration file is must be on classpath:

	$ java -DnetworkCalibration=networkCalibration-Gigabit.cfg \
	    -cp lib/asm-all-4.0.jar:build/minha.jar:conf ...

On Linux operating systems, to use the thread-local high precision timer
add folder build/csrc to library path:

	$ java -Djava.library.path=build/csrc ...

## vJVM Options

Each run can receive one or more main classes in the form:

	$ java -cp lib/asm-all-4.0.jar:build/minha.jar
	pt.minha.tools.Runner vJVM, \
	    [vJVM, ...]
    
Where each vJVM is one the following rules:

	[-d=X] N MAIN ARGS
	[-d=X] IP MAIN ARGS
	[-d=X] MAIN ARGS
	[-d=X] MAIN
 
Where:

	-d=X  X time in seconds at which the vJVM will be started
	N     number of vJVM replicas
	IP    numerical address
	MAIN  main class
	ARGS  arguments of the main class 
