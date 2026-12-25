# Virtualization fundamentals: 
   ## Host Vs Guest
    **Host:** A physical computer providing computing resources.
    
    **Guest:** A virtual machine that's running its own operating system using resources the host allocates.
  
  ### My understanding: My desktop would be the Host of my VMs so created guest(s) will use my desktop resources that I allocate. 

  ## Virtualization and it's purpose
    **What is virtualization?:** to my understanding Virtualizations is technology that allows people to create multiple virtual machines with their own operating systems using resources from the machine that is hosting.
    
    **why would an enterprise Use Virtualization?:** I see enterprises using virtualization to create a cost efficient workspace (reduce hardware, electricity, cooling, and maintenance). Its cheaper to buy one computer 
    with enough resources to run 50 virtual machines then buying 50 separate computers.
    
    **virtualization & My Home lab:** My whole goal for this project is to create a replica of an business and how its like to operate, design, and implement Technical issues and solutions. I don't have access or the money to buy multiple machines to represent a system to monitor after so i resulted to virtualization.

  ### My Understanding: Virtualization is a technology and Hyper-V is a Hypervisor that will allow me to use my desktop as a host and to allocate my desktop resources to create an enterprise workplace environment with guests to simulate and practice designing, configuring, managing, and troubleshooting It infrastructure. 

  
  ## Hypervisors
    **What Is a Hypervisor?:** A hypervisor is a software the creates and runs VMs and managed their access to physical hardware resources. There are two types of Hypervisors both have a physical host 
    
    **Type 1 Hypervisor (Bare-Metal):** Type 1 Hypervisor doesn't have a conventional host OS like Oracle Virtual box. Just runs on the physical hardware 
    
    **Type 2 Hypervisor (Hosted):** Type 2 Hypervisor has a conventional host in between the software and hardware.

    **Why I Chose Hyper-V** I chose Hyper-V because my Desktop CPU allow virtualizations, I'm running windows 11 pro and i know most enterprises use a type 1 hypervisor.
    
    **My Understanding** Hypervisor is a software that create, runs VMs, and manage my physical hardware resources. I also know there are two types of hypervisor, Hypervisor 1 which is used in enterprises functions only on the hosts hardware no need for a conventional host OS. Type 2 requires a conventional host which could useful if your cant run type 1 or doing testing for software. but you could me prone to more issues if the host application is having issues as well. 


  ## Virtual Hardware

    **Virtual CPU (vCPU):** A vCPU is a virtual processor presented to a guest operating system. The hypervisor schedules its execution on the physical processor's logical processors.

    **Virtual Memory (RAM):** Unlike CPU scheduling, fixed memory allocation reserves physical memory for a running virtual machine.

    **Fixed vs. Dynamic Memory** Fixed memory means that the selected memory allocated to a VM will stay allocated while running. Dynamic Memory which Hyper-V supports allows the hypervisor to adjust the ram allocation based on demands. 

    **Virtual Hard Disk (VHDX)** a file stored on your physical storage device that acts as a hard drive for a virtual machine.

    **Fixed vs. Dynamically Expanding VHDX** Same applied to dynamic and fixed memory. 

    **Virtual Network Interface Card (vNIC)** A virtual network adapter supports networking concepts you would encounter with a physical NIC, including MAC addresses, IP addressing, Ethernet communication and VLAN configurations.

    **My Understanding** While doing this home lab, I need to be aware of how much of my desktop's physical resources are being used by my virtual machines. CPU resources are scheduled by the hypervisor, fixed RAM is reserved while a VM is running, and dynamically expanding virtual disks grow as data is written. Running multiple virtual machines can affect my gaming experience because they share my desktop's physical resources. Shutting down my VMs when they are not needed will release their allocated CPU and memory resources. 
    
    **Resource Allocation and Hardware Limitations** Based on my desktop specifications, RAM will likely be my primary limitation when running multiple virtual machines and multitasking.
    My desktop has:
    - AMD Ryzen 5 5600X
    - 6 physical cores and 12 logical processors
    - 16 GB DDR4 RAM
    - 2 TB of storage
    I can use Windows Task Manager and Hyper-V monitoring tools to investigate CPU, memory, disk, and network utilization to identify potential performance bottlenecks.

  
## Checkpoints vs. Backups

    **What Is a Checkpoint?** A checkpoint captures the state of a virtual machine at a particular point in time, allowing you to revert changes if something goes wrong.

    **Standard vs. Production Checkpoints**Standard checkpoints capture the virtual disk and, when the VM is running, its memory state. They can return a VM to its previous running state and are useful for testing and experimentation. Production checkpoints create a data-consistent recovery point without capturing the VM's running memory. They use technologies such as Volume Shadow Copy Service (VSS) for Windows guests and are generally preferred in production environments. 

    **Checkpoints vs. Independent Backups** checkpoints are for rollbacks not data recovery like independent backups. 

    **Risks of Long-Term Checkpoint Retention** Increase storage consumption and loss of progress can happen. 

    **How I Will Use Checkpoints in My Home lab** I will use checkpoints as rollbacks so before doing any significant changes i will create a checkpoint and make sure to remove the older checkpoint using the Hyper-V interface and not deleting it from my file explorer. 

    **My Understanding** At first i thought checkpoints and backups were the same but after researching and learning they are very different. I understand the i should treat checkpoints as an undo button for my VM configuration.  

## Notes 
   **redundancy:** Means having additional components or resources that can maintain functionality id another component fails. 
   **Incremental backup Vs differential:** Incremental saves changes from the previous backup and Differential save changes since the last FULL backup 
