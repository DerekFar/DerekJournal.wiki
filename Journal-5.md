# Chapter 11 from A++ Textbook
Creating
Evaluating 
Analyzing
Applying 
Understanding
Remembering
Bloom’s taxonomy is a classification of how people normally progress through the learning process. There are six steps in Bloom’s taxonomy. Most people start at remembering then understanding and so forth until you are at the point of creation. 
Computers are needed for a plethora of reasons, depending on what the user needs the computer for the system will be designed differently. A grandmother will not need the same PC as a 13-year-old gamer! 
Below are the important components of a computer based on the main purpose of the computer. 
Computer System Design	Important Components
Graphic/CAD/CAM Workstations 	Multicore CPU, SSD, High-end GPU, large HDs, Max system RAM
Gaming PCs	Multicore CPU, High-end GPU, High definition sound card, High-end cooling, SSD, large amount of RAM
Audio/Video Editing Workstations 	Specialized GPU with max video RAM, Specialized audio card, Very fast/large HDs, Multicore CPU, dual monitors, large amount of RAM
Network-Attached Storage Devices (NAS)- single box that contains multiple HDs used for storing photos, movies etc. Can also be a row of HDs which provide storage for multiple servers and users in RAID array	Media streaming, File streaming, Gigabit NIC, RAID array, multiple HDs, Multiple SSDs
Virtualization Workstations- a workstation that has atleast one OS in its own virtual machine that is separate from host OS 	Max CPU cores, Max RAM, fast/large HDs, SSDs
Thin Client Workstations- desktop that runs applications from server	Minimum requirements for OS, Network connectivity, only used for basic applications
Standard Thick Client Workstations- all in one computer	Minimum requirements for OS, desktop applications
Home Servers- computer used to store data	Multiple HDs in RAID array, multiple CPUs/ cores, 8GB or more RAM
Industrial Computers- computer used for specific trade 	Recommended hardware requirements based on applications used
Mobile Computers (laptop/tablet)	Sufficient RAM

Some companies may request their computer designs to be green so it’s important to build computers with energy conservation in mind! The EPEAT rating system was designed to identify products that have a green design. There is also ENERGY STAR which rates products on energy efficiency meaning the product must have low energy requirements, low-power modes, and efficient power supplies.
The motherboard, chipset and CPU are all directly related to each other so its important you make sure the parts are compatible with each other before buying! A site like pcpartpicker.com is great for helping with compatibility. Processor technology length is measured in nanometers (1x10-9). Typically, the smaller a processor is the cooler it will run. With lower heat, some components can run faster. The type of motherboard you choose to use dictates the type of memory supported, the maximum amount of memory and maximum memory speed. The most important design consideration for memory is to take advantage of dual/triple/quad channeling whenever possible. Also consider the chipset, CPU size, motherboard socket size, CPU cooling, RAM & number/type of pots when dealing with the motherboard! 
The storage subsystem consists of magnetic or flash technologies for internal or external HDs, flash storage or optical drives.
The table below helps with storage device options.
Feature	Design considerations 
Internal connectivity	SATA or M.2
Internal power	Molex or SATA power connector
Internal physical size	1.8, 2.5, 3.5, or 5.25 inches, with an available expansion slot in the case
External connectivity 	USB, IEEE 1394 (FireWire), eSATA, or eSATAp port NIC
External power	Either external power cord or power provided by the USB, IEEE 1394, or eSATAp port
Storage technology 	Magnetic (hard drive or optical drive); SATA 1.5, 3, or 6 Gb/s (SATA1, SATA2, or SATA3), M.2, flash memory (SSD, flash drives, and flash media), or hybrid (magnetic and SSD)
Special storage	Multiple drives, if RAID is used NAS to share storage with other computers
Storage device speed	5400, 5900, 7200, 10000, or 15000 RPM for magnetic drives Transfer rate for SSDs
Input/output operations per second (IOPS) for both magnetic drives and SSDs, which is a measurement that takes into account sequential reads/writes as well as random reads/writes
Optical drive capability	Read only or read & write
Optical drive technology 	Red-violet and/or blue lasers
Drive buffers	Both HDs and optical drives can have buffers which increase data transfer speed 
External considerations 	What other devices share the port? 

When your computer is not working properly the goal is to return the computer to the state it was in before issues arised. Troubleshooting can be very challenging so technicians must use reasoning and take logical steps to get to the bottom of the problem. Each case is different but logical troubleshooting can be broken into six steps. 
Step 1- Identify the problem 
Step 2- Establish a theory of probable cause 
Step 3- Test the theory to determine cause 
Step 4- Establish a plan of action to fix the issue and implement a solution  
Step 5- Verify system functionality 
Step 6- Document findings, outcomes, and actions 
The three most important components if I was building a computer for myself would be the CPU, GPU and RAM. If I was building a computer for another family member such as my father I would just make sure it had plenty of storage, network connectivity and basic components as it would only be used to browse the web and run non-intensive applications. 
Today I had to “troubleshoot” because I was trying to set up a virtual machine using VirtualBox but I was getting an error saying the VM was created using virtual acceleration but the host PC doesn’t have virtual acceleration on. I fixed the issue by going to “recovery” in windows settings then by clicking “restart now”. Then I pressed troubleshoot and clicked on UEFI Firmware Settings after that. Next, I entered by BIOS by clicking F2 during the bootup and entered advance mode by clicking F7. Finally, I found “CPU Configuration” and ticked the Virtualization Technology box. This fixed my issue and I no longer had any issues using VirtualBox! I did not follow the steps the book recommended and I don’t think following the steps would have helped any better because I googled the issue I was having and followed the guide to fix it. 



