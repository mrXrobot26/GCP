# EP-06: Compute Engine, VM Types and VM Manager

**English** | [عربي](README.ar.md)

With IAM out of the way, we get to the first compute service: **Compute Engine**. It gives you virtual machines (VMs) running on Google's servers, and a lot of Google Cloud is built on top of it. Whatever you need to run, from a small script that runs once a week to a big application or a machine learning model in training, it can run on Compute Engine.

This part covers what you get with Compute Engine, how VM types are organized and named, how to pick the right size, the different ways to get and pay for a VM (on-demand, Spot, reservations and discounts), sole-tenant nodes, and VM Manager, which looks after the OS on many VMs at once.

## Compute Engine is IaaS

A quick refresher on how VMs work. A physical server runs its own OS, the **host OS**, and on top of it a **hypervisor**. The hypervisor splits the server's CPUs, memory and disks into several virtual machines. Each VM gets its own OS, the **guest OS**, then whatever libraries and runtimes your app needs, then the app itself. If VMs are new to you, it's worth reading a short intro on virtualization first. Here we focus on how Google Cloud does it.

Compute Engine is Google Cloud's **Infrastructure as a Service (IaaS)**. Google takes care of everything below the VM: the hardware, the host OS, the hypervisor, the data centers and the network between them. You get the VM and choose its OS, and from there it's yours: keeping the OS patched, installing what you need, running your app and deciding which ports are open.

![One physical server in a Google data center. At the bottom, the hardware, the host OS and the hypervisor are managed by Google, along with the data centers, power, cooling and network. On top run three VMs, each with a guest OS, libraries and runtimes, and your app. Those are yours: OS updates and security patches, the packages you install, your app and its data, which ports are open, and the machine type and disks you pick.](images/iaas-layers.drawio.svg)

That line matters. If the OS on your VM has a security hole and nobody patches it, that's on you, not on Google. VM Manager, at the end of this part, helps with exactly that.

## Machine families, series and types

Compute Engine offers a lot of VM shapes, organized in three levels:

- **Machine family**: machines built for one kind of workload, like general-purpose or memory-optimized.
- **Machine series**: each family has several series, like E2, N2 or C3. The letter says what the series focuses on, and the number is the generation: N1 is older than N2, and a higher number usually means newer CPUs.
- **Machine type**: a fixed number of vCPUs and amount of memory within a series, like `n2-standard-4`. This is what you actually pick when you create a VM.

### The families

**General-purpose** machines balance CPU, memory and price, and they fit most apps: web and app servers, mobile backends, microservices, dev and test machines, and small or medium databases. When you're not sure, start here. Inside this family, E2 is the cheapest and fine for everyday workloads, the N series (N2, N4 and so on) is balanced and flexible, and the C series (C3, C4) gives higher, more consistent performance.

The other families are for workloads where one resource matters more than the rest:

| Family | What you get | Good for | Some series |
|---|---|---|---|
| Compute-optimized | The highest performance per core | HPC, game servers, compute-heavy batch jobs | C2, H3, H4D |
| Memory-optimized | Much more memory per vCPU, up to several TB | Large in-memory databases like SAP HANA, analytics | M3, M4, X4 |
| Storage-optimized | Lots of fast local SSD per vCPU | SQL and NoSQL databases, search, data analytics | Z3, Z4D |
| Accelerator-optimized | GPUs attached | Training and serving ML models, video transcoding, rendering | A3, A4, G2, G4 |
| Network-optimized | Very high network bandwidth | Network and security appliances, I/O-heavy databases | C4N, M4N |

![General-purpose is the starting point: a balance of CPU, memory and price, with series like E2, N1, N2, N2D, N4, C3, C4 and T2D, good for web and app servers, microservices, dev and test, and small and medium databases. Below it, the optimized families. Compute-optimized (C2, H3, H4D) has the fastest cores. Memory-optimized (M3, M4, X4) has lots of memory per vCPU. Storage-optimized (Z3, Z4D) has lots of fast local SSD. Accelerator-optimized (A3, A4, G2, G4) has GPUs. Network-optimized (C4N, M4N) has very high network bandwidth.](images/machine-families.drawio.svg)

Series differ in the CPU platform they run on, how many vCPUs and how much memory they go up to, the ratio of memory to vCPUs, the disks they support, network bandwidth and price. Don't try to memorize them; the list changes as new series come out. What you need is to understand what each family is for, and to know where to look things up. The [machine families guide](https://docs.cloud.google.com/compute/docs/machine-resource) has a table of every series.

### Reading a machine type name

A machine type name has three parts: the series, the predefined type and the number of vCPUs. Take `n2-standard-4`:

- `n2` is the series.
- `standard` is the predefined type. It sets how much memory you get per vCPU.
- `4` is the number of vCPUs.

So `n2-standard-4` has 4 vCPUs and 16 GB of memory. Another one: `c3-standard-22` has 22 vCPUs and, being `standard`, 88 GB of memory.

These are the predefined types, from less to more memory per vCPU:

| Type | Memory per vCPU |
|---|---|
| `highcpu` | 1 to 3 GB, usually 2 |
| `standard` | 3 to 7 GB, usually 4 |
| `highmem` | 7 to 12 GB, usually 8 |
| `megamem`, `hypermem`, `ultramem` | From 12 GB up to 31 GB, mostly in the memory-optimized series |

![The name n2-standard-4 split into three parts. n2 is the series: general-purpose, the N series, second generation. standard is the predefined type, which sets the memory per vCPU, about 4 GB for standard. 4 is the number of vCPUs, so 4 times 4 GB gives 16 GB of memory. Below, the predefined types from less to more memory per vCPU: highcpu about 2 GB, standard about 4, highmem about 8, megamem about 14, hypermem about 16, and ultramem 24 to 31.](images/machine-type-name.drawio.svg)

Two more kinds you'll see:

- **Custom machine types.** If no predefined type fits, the N and E series let you choose the exact number of vCPUs and amount of memory. They cost about 5% more than the same size as a predefined type.
- **Shared-core machine types**, like `e2-micro`, `e2-small` and `e2-medium`. They share a physical core and can use more CPU for short bursts. They're cheap, and fine for small apps with light traffic.

### Keep the price next to the specs

Two machine types can both handle your workload and still have very different prices. So when you compare, look at what each one costs, not only at what it gives you. The [VM pricing page](https://cloud.google.com/compute/vm-instance-pricing) and the pricing calculator help here.

## Picking the right size

Your first pick is rarely the final one. Run your real workload on the VM, load test it, watch how it behaves, and change the machine type if you need to. Keep doing that after you go to production, because workloads change. Be ready to find out that the machine you picked isn't the right one.

Google helps with two kinds of recommendations, and both are free:

- **Machine type recommendations**, also called rightsizing recommendations. Compute Engine watches the CPU and memory use of each VM over the last 8 days. If a VM barely uses what it has, it suggests a smaller machine type; if it's always at the limit, a bigger one. They're based on averages over 60-second intervals, so very short spikes don't show up in them.
- **Idle VM recommendations.** Compute Engine looks at each VM's CPU and network use over an observation period, 14 days by default, and flags VMs that do almost nothing, suggesting you stop them. These are the VMs someone created for a test and forgot.

You'll see both in the console, on the **VM instances** page, and you can also get them with gcloud (see [Try it](#try-it)).

## On-demand, Spot and reservations

A VM is a **zonal resource**: it lives in one zone. And a zone, which is one or more data centers (EP-01), has a limited number of servers. The way you get your share of that capacity is called the **provisioning model**.

### On-demand

This is the normal way, called the standard provisioning model. You ask for a VM, and if the zone has room for that machine type, you get it. You pay for every second it runs, after a one-minute minimum, and it stays until you stop or delete it.

### Spot VMs

At any moment, a zone has capacity that nobody is using. Compute Engine sells it as **Spot VMs**, at 60% to 91% off the on-demand price. Paying 10% of the normal price for a VM is a very good deal.

The catch is that Compute Engine can take that capacity back at any time, for example when on-demand customers need it. This is called **preemption**. The VM gets a short warning, up to 30 seconds by default, and then Compute Engine either stops it (the default) or deletes it, depending on what you chose when you created it. Spot VMs also have no SLA, and they don't get moved to another server during maintenance.

So Spot VMs are for work that can be interrupted and picked up again:

- Batch jobs that process data in chunks. If a VM goes away, the job slows down, and that chunk runs again later. Nothing is lost, and nobody is waiting on it live.
- CI/CD runners, rendering and simulations.
- Dev and test environments.

Used the right way, even in production (extra workers that pull jobs from a queue, for example), Spot VMs can cut your bill a lot. Just don't put anything on them that can't handle the VM disappearing.

You may also come across **preemptible VMs**. They're the older version of Spot VMs, and they were always stopped after 24 hours at most. Spot VMs have no maximum runtime, so use Spot for anything new.

### Reservations

Reservations solve the opposite problem. Some machine types are in high demand, like VMs with GPUs for training AI models, and sometimes a zone has none left when you ask. Say you finished your proof of concept, you know the machine type and the zone you need, and you can't risk not getting it. You create a **reservation**: Compute Engine sets capacity aside for that machine type in that zone, just for you, and you create VMs on it whenever you want.

- You pay for the reserved resources at the on-demand price for as long as the reservation exists, whether VMs are using it or not. Deleting the VMs doesn't stop the charges; deleting the reservation does.
- The capacity has to be available at the moment you create the reservation. A reservation can't fix an "out of capacity" error you're already getting.
- For capacity you'll need later, like a product launch, **future reservations** let you ask for it for a date up to a year ahead.
- Reservations work together with committed use discounts (below), which is how you bring their cost down.

![One zone, three ways to get a VM. On-demand: you ask for a VM and get it if the zone has room, and you pay per second while it runs. Spot: it runs on the zone's spare capacity at 60% to 91% off, and Compute Engine can take it back at any time by stopping or deleting it. Reservation: capacity held for you for one machine type in the zone; you pay for all of it at the on-demand price while the reservation exists, even the part no VM is using.](images/provisioning-models.drawio.svg)

## Sole-tenant nodes

Normally the physical server under your VM is a **multi-tenant host**: VMs from different customers share it, kept apart by the hypervisor. You never see the other customers, and they never see you.

A **sole-tenant node** is a physical server dedicated to your project's VMs. You can still run several VMs of different sizes on it, but nobody else's.

Why would you want that?

- **Licenses.** Some software is licensed per physical core or per CPU. On a sole-tenant node you know exactly which hardware your VMs run on and can track its cores, so you can bring your own license (BYOL).
- **Security and compliance.** Some rules, often in finance or healthcare, require your workloads to be physically separate from everyone else's. You don't share the hardware with anyone.
- **Performance and control.** No other customer's workloads share the hardware, and you decide which of your VMs go on which node and how the node handles maintenance.

The cost: once you create a node, you pay for all of its vCPUs and memory, whether your VMs fill it or not, plus a 10% sole-tenancy premium. The VMs you put on it don't cost extra.

![Left: a multi-tenant host, the default. One physical server runs VMs that belong to customers A, B and C, all on the same hypervisor. Right: a sole-tenant node. The same kind of server, but every VM on it belongs to your project. The reasons to pay for a whole server are licenses counted per core or per CPU, compliance rules that need your own hardware, and control over which VMs share the server and when it gets maintenance. You pay for every vCPU and GB on the node, plus a 10% premium.](images/sole-tenant.drawio.svg)

## Discounts

Google Cloud gives discounts to encourage you to run your workloads on it for the long term. Besides Spot, there are two.

### Committed use discounts (CUDs)

You commit to using Compute Engine for 1 or 3 years, and in return you get a big discount. There are two kinds:

- **Resource-based CUDs.** You commit to a set amount of resources, like vCPUs, memory or GPUs, in one region. The discount goes up to 55% for most machine series, and up to 70% for memory-optimized ones. A 3-year commitment gets a bigger discount than a 1-year one.
- **Compute flexible CUDs.** You commit to a minimum hourly spend instead, and the discount can cover Compute Engine, GKE and Cloud Run.

You're billed for the commitment every month until the term ends, whether you use it or not. So CUDs fit steady, predictable workloads: "this app will run for at least a year, on about this many vCPUs, so let's commit and save."

### Sustained use discounts (SUDs)

These ones are automatic. When a resource runs for more than 25% of a month, you get a discount on every extra hour, and it grows the longer it runs. A VM that runs the whole month gets up to 20% or 30% off, depending on the series.

They only apply to some older series, though: N1, N2, N2D, C2, M1 and M2, plus sole-tenant nodes of those types and GPUs attached to N1 VMs. Newer series like E2, C3, C4 and N4 don't get SUDs. For those, the way to save is CUDs. And usage that a commitment already covers doesn't also get a SUD.

| | Spot VMs | Committed use discounts | Sustained use discounts |
|---|---|---|---|
| How you get it | Create the VM as Spot | Buy a 1-year or 3-year commitment | Automatic, after 25% of the month |
| Discount | 60% to 91% | Up to 55%, or 70% for memory-optimized | Up to 20% or 30% |
| The catch | The VM can be taken back at any time | You pay even if you don't use it | Only N1, N2, N2D, C2, M1 and M2 |

## VM Manager

Say your project now has dozens of VMs. Each one has its own OS, its own packages and its own apps. Then a security patch comes out. Without help, you'd SSH into every VM, one by one, and install it, and that gets harder with every VM you add.

**VM Manager** is a set of tools for managing the OS on many VMs, Linux and Windows, from one place. It has three parts:

- **OS inventory management** collects details from each VM: the OS and its version, the installed packages, and the updates that are waiting. You can see at a glance which VMs are missing a security patch.
- **Patch** applies OS patches to many VMs at once, either right away or on a schedule. You pick the VMs by label, zone or name, so you can patch the test VMs before the production ones, and it reports which VMs are up to date.
- **OS policies** keep your VMs in the state you describe: install or remove packages, keep them updated, put files in place, run scripts. It's handy for things every VM should have, like a monitoring agent or a startup configuration.

VM Manager works through the **OS Config agent**, which comes preinstalled on most of Google's public images. Turning VM Manager on enables the OS Config API in the project and activates the agent on the VMs. It isn't free: the first 100 VMs per billing account each month are, and after that there's a small hourly fee per VM.

![VM Manager on the left, with three tools. OS inventory management collects the OS version, installed packages and available updates. Patch patches the OS now or on a schedule, on VMs picked by label, zone or name. OS policies keep packages, files and scripts the way you want on every VM. All three reach your VMs through the OS Config agent running on each one. The agent comes preinstalled on most public images, and 100 VMs are free per billing account each month.](images/vm-manager.drawio.svg)

That's the overview. There's a lot more to VM Manager than this, and you'll meet it again once you have more VMs to look after.

## Try it

You need a project with the Compute Engine API turned on, like the one from EP-02. The VM below costs a fraction of a cent for the few minutes you'll keep it.

List the E2 machine types in a zone, with their vCPUs and memory:

```bash
gcloud compute machine-types list \
    --filter="zone:europe-west3-a AND name~^e2-" \
    --format="table(name, guestCpus, memoryMb)"
```

Check the name rule on one machine type. This prints `4` and `16384`, that is, 4 vCPUs and 16 GB:

```bash
gcloud compute machine-types describe n2-standard-4 \
    --zone=europe-west3-a --format="value(guestCpus, memoryMb)"
```

Create a small Spot VM that gets stopped, not deleted, if Compute Engine takes it back:

```bash
gcloud compute instances create spot-demo \
    --zone=europe-west3-a \
    --machine-type=e2-small \
    --provisioning-model=SPOT \
    --instance-termination-action=STOP
```

Look at its scheduling settings. Among them you'll see `provisioningModel: SPOT` and `instanceTerminationAction: STOP`:

```bash
gcloud compute instances describe spot-demo \
    --zone=europe-west3-a --format="yaml(scheduling)"
```

Ask for machine type recommendations in that zone. On a new VM the list will be empty, since Compute Engine needs 8 days of data first, but on a project with older VMs it's worth running now and then:

```bash
gcloud recommender recommendations list \
    --project=PROJECT_ID --location=europe-west3-a \
    --recommender=google.compute.instance.MachineTypeRecommender
```

Clean up. Deleting the VM also deletes its boot disk:

```bash
gcloud compute instances delete spot-demo --zone=europe-west3-a
```

## Recap

- Compute Engine gives you VMs on Google's servers. It's IaaS: Google manages the hardware, host OS and hypervisor, and you manage the guest OS and everything on it.
- VM shapes come in families (general-purpose, compute-, memory-, storage-, accelerator- and network-optimized), then series (E2, N2, C3…), then machine types.
- A machine type name is series, predefined type and vCPUs: `n2-standard-4` is 4 vCPUs with about 4 GB of memory each.
- Start with general-purpose, test with your real workload, and adjust. Rightsizing and idle VM recommendations are free and help you do that.
- Compare prices, not only specs. Two machine types that both fit can cost very different amounts.
- On-demand VMs are the default. Spot VMs are 60% to 91% cheaper but can be stopped or deleted at any time, so use them for work that can be interrupted.
- A reservation guarantees capacity in a zone, and you pay for it whether you use it or not.
- A sole-tenant node is a whole physical server for your project, for licenses, compliance or control. You pay for the whole node plus 10%.
- CUDs give up to 55% (70% for memory-optimized) for a 1-year or 3-year commitment. SUDs are automatic, up to 20% or 30%, but only on some older series.
- VM Manager handles OS inventory, patching and OS policies across many VMs, through the OS Config agent.

## Test yourself

1. On Compute Engine, who's responsible for patching the OS inside your VM?
2. What's the difference between a machine family, a machine series and a machine type?
3. How many vCPUs and how much memory does `n2-highmem-8` have, roughly?
4. Your app keeps a large database in memory. Which family would you look at first?
5. You created a VM and you're not sure it's the right size. What do you do?
6. What do idle VM recommendations look at, and over how long by default?
7. A nightly job processes images in batches and can resume from where it stopped. Which provisioning model fits, and why?
8. What happens to a Spot VM when Compute Engine needs its capacity back?
9. You have a reservation for 4 VMs but only 2 are running. What do you pay for?
10. Give two reasons to use a sole-tenant node.
11. Your project runs only C3 and E2 VMs all month. Do you get sustained use discounts?
12. You have 80 VMs and need to apply a security patch to the Linux ones in production. What would you use?

<details>
<summary>Answers</summary>

1. You. Google manages the hardware, the host OS and the hypervisor; the guest OS and everything on it are yours.
2. A family is a group of machines for one kind of workload, like general-purpose. A series is a generation and focus within a family, like N2. A machine type is a fixed size within a series, like `n2-standard-4`.
3. 8 vCPUs, and since it's `highmem`, about 8 GB per vCPU, so 64 GB of memory.
4. Memory-optimized, which gives much more memory per vCPU.
5. Test it with your real workload and load tests, watch it, and change the machine type if needed. After a while, check its machine type recommendations, which use the last 8 days of CPU and memory data.
6. CPU and network use, over 14 days by default.
7. Spot VMs. The job can be interrupted and picked up again, and Spot costs 60% to 91% less.
8. It gets a short warning, then Compute Engine stops it (the default) or deletes it, depending on its termination action.
9. All 4. You pay for everything the reservation holds, at the on-demand price, until you delete the reservation.
10. Any two of: software licensed per core or per CPU (BYOL), compliance rules that require physical isolation, and control over which VMs share the server and how it handles maintenance.
11. No. SUDs only apply to N1, N2, N2D, C2, M1 and M2. For C3 and E2, look at committed use discounts.
12. VM Manager's Patch, with the VMs picked by label (for example `env=prod`) and OS. OS inventory management shows which VMs are missing the patch in the first place.

</details>

## Next

[EP-07: Compute Engine disks, OS images and instance groups](../EP-07-Compute-Engine-Disks-OS-Images-and-Instance-Groups/README.md).

---

<sub>Useful links: [Machine families guide](https://docs.cloud.google.com/compute/docs/machine-resource) · [Spot VMs](https://docs.cloud.google.com/compute/docs/instances/spot) · [Reservations](https://docs.cloud.google.com/compute/docs/instances/reservations-overview) · [Future reservations](https://docs.cloud.google.com/compute/docs/instances/future-reservations-overview) · [Sole-tenant nodes](https://docs.cloud.google.com/compute/docs/nodes/sole-tenant-nodes) · [Committed use discounts](https://docs.cloud.google.com/compute/docs/instances/committed-use-discounts-overview) · [Sustained use discounts](https://docs.cloud.google.com/compute/docs/sustained-use-discounts) · [Machine type recommendations](https://docs.cloud.google.com/compute/docs/instances/apply-machine-type-recommendations-for-instances) · [Idle VM recommendations](https://docs.cloud.google.com/compute/docs/instances/idle-vm-recommendations-overview) · [VM Manager](https://docs.cloud.google.com/compute/vm-manager/docs/overview) · [VM pricing](https://cloud.google.com/compute/vm-instance-pricing)</sub>
