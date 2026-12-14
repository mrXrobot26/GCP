# EP-07: Disks, OS Images and Instance Groups

**English** | [عربي](README.ar.md)

In EP-06 we picked a machine type: how many vCPUs and how much memory a VM gets. But a VM needs more than that. It needs a disk to boot from and to keep its data on, an operating system on that disk, and usually some software installed before it's any use. And once one VM works, you'll often want several of them, all the same.

This part covers the disk types Compute Engine offers and when to use each, boot disks and OS images (public and custom), startup scripts that set a VM up when it boots, and instance groups, managed and unmanaged, which let you run many VMs as one. It ends with a short way to choose between standalone VMs, an unmanaged group and a managed group.

## Disks

Every VM has at least one disk, the **boot disk**, which holds the operating system and boots the VM. You can add more disks for your data. To the VM, these are ordinary drives: it formats them and mounts them like the disk in your laptop. (The docs say disk, volume and block storage, and they all mean the same thing.)

Disks come in two kinds:

- **Durable disks**: Persistent Disk and Hyperdisk. They aren't inside the server that runs your VM. They live in Google's storage systems and reach your VM over Google's network. Your data survives when the VM stops, and even when the VM is deleted, if you keep the disk. You can detach a disk and attach it to another VM, take snapshots of it, and make it bigger while it's in use.
- **Temporary disks**: Local SSD. These are physically attached to the server that hosts your VM. They're the fastest, but the data doesn't outlive the VM.

### Local SSD

A Local SSD sits right next to the VM, with no network in between, so it gives the highest IOPS and the lowest latency. The price is that its data is tied to the VM:

- It survives a reboot of the guest OS, and live migration, when Google moves your VM to another host for maintenance.
- It's lost when you stop or delete the VM, when a Spot VM is taken back, and when the host fails and the disk can't be recovered in time.

So Local SSD is for data you can afford to lose: caches, scratch space while you process something, and temporary files like the `tempdb` of SQL Server. A few more rules: you add Local SSD only when you create the VM, never later; it can't be a boot disk; you can't take snapshots of it; and shared-core types like `e2-small` can't have it. It comes in fixed-size disks, 375 GiB each on many machine series, and you attach several if you need more space.

### Persistent Disk types

Persistent Disk is the classic durable disk. It comes in four types:

| Type | Name in gcloud | Built on | Good for |
|---|---|---|---|
| Standard | `pd-standard` | HDD | Backups, archives, and large sequential reads and writes. The cheapest per GB |
| Balanced | `pd-balanced` | SSD | Most workloads, and boot disks. A balance of price and performance |
| SSD (performance) | `pd-ssd` | SSD | Databases and busy apps that need low latency and more IOPS |
| Extreme | `pd-extreme` | SSD | High-end databases like SAP HANA or Oracle. You set the IOPS you want. Only on a few machine series |

From standard to extreme, the price goes up and so does the performance. Disk performance is measured three ways:

- **IOPS**: how many read and write operations the disk can do per second.
- **Throughput**: how much data it can move per second, in MB/s.
- **Latency**: how long a single operation takes.

One thing to know about Persistent Disk: its performance grows with its size. A bigger disk gets more IOPS and throughput, up to the limits of the VM. So sometimes you make a disk bigger for the speed, not the space.

![Two groups of disks along a scale that goes from lower cost per GB on the left to higher performance on the right. Persistent Disk is durable and reaches the VM over Google's network: Standard (pd-standard, HDD) for backups, archives and large sequential reads and writes; Balanced (pd-balanced, SSD) for most workloads and boot disks; SSD (pd-ssd) for databases and busy apps that need low latency; Extreme (pd-extreme, SSD) for high-end databases, where you set the IOPS, on few machine series. Local SSD sits inside the host: caches and scratch space, and the data is lost when the VM stops or is deleted. Below, Hyperdisk, the newer generation of durable disks: Google recommends it wherever the machine series supports it, the newest series like C4 and N4 only take Hyperdisk, and you pick the size and, separately, the IOPS and throughput. Its types are Balanced for most workloads, Balanced HA across two zones, Extreme for the highest IOPS, Throughput for analytics, and ML for data many VMs read.](images/disk-types.drawio.svg)

### Hyperdisk, the newer generation

That table is the classic picture. Google's newer generation of durable disks is **Hyperdisk**, and Google now recommends it wherever your machine series supports it. The newest series, like C4 and N4, only take Hyperdisk; older ones like E2 and N2 use Persistent Disk.

The big difference: with Persistent Disk, performance comes with size. With Hyperdisk, you choose the size, and separately the IOPS and throughput you want, and you can change the performance while the disk is in use. The types:

- **Hyperdisk Balanced**: for most workloads and boot disks. The default choice.
- **Hyperdisk Extreme**: the highest IOPS, for the biggest databases.
- **Hyperdisk Throughput**: high throughput at a low price, for analytics like Hadoop or Spark, and for cold data.
- **Hyperdisk ML**: for machine learning data that many VMs read at the same time.
- **Hyperdisk Balanced High Availability**: Hyperdisk Balanced copied to two zones (more on that just below).

The [disk docs](https://docs.cloud.google.com/compute/docs/disks) list which disk types each machine series supports.

### Zonal or regional

Like a VM, a disk lives somewhere:

- A **zonal disk** lives in one zone, and the VM it's attached to has to be in that same zone. Google spreads its data over many physical drives in that zone, so one broken drive loses nothing. But if the whole zone goes down, the disk can't be reached until the zone comes back.
- A **regional disk** is copied to two zones in the same region, synchronously: every write goes to both copies before it counts as done. Your VM runs in one of the two zones. If that zone fails, you start a VM in the other zone and force-attach the disk to it, and all your data is there. This is regional Persistent Disk, which works with E2, N1, N2 and N2D VMs, or Hyperdisk Balanced High Availability on newer series.

A regional disk costs twice as much per GB as a zonal one, and writes are a bit slower, since each one has to reach two zones. It's worth it for stateful apps that must survive a zone failure, like a database the business depends on.

![A region, europe-west3, with two zones. In zone a, a zonal disk: vm-1 reads and writes it, and a VM in zone b can't use it. If zone a goes down, the disk can't be reached until the zone is back. Below, a regional disk: one disk with a copy in each zone. vm-1 in zone a reads and writes the copy in zone a, every write also goes to the copy in zone b, and a standby VM in zone b can force-attach the disk if zone a fails. A regional disk costs twice as much per GB as a zonal one, and writes are a bit slower.](images/zonal-regional-disks.drawio.svg)

### Sharing a disk between VMs

Normally a disk is attached to one VM, which reads and writes it. You can share a disk in two ways:

- **Read-only mode**: several VMs attach the same disk, and none of them can write to it. Handy for data many VMs need to read, like a dataset or reference files.
- **Multi-writer mode**: several VMs read and write the same disk at the same time. Hyperdisk Balanced supports it, for up to 8 VMs, and it needs software built for shared disks, like a cluster file system or a clustered database. Normal file systems like ext4 or NTFS would corrupt the data.

The read-only setting applies to every VM the disk is attached to. You can't have one VM writing while the others only read. When many VMs need to share files they write to, a file share like Filestore, or a Cloud Storage bucket, is usually a better tool than a shared disk.

## Boot disks and OS images

The boot disk needs an operating system on it, and that's what an **OS image** is for. An image is a template for a boot disk. When you create a VM, you pick an image, and Compute Engine makes a new boot disk from it for that VM.

### Public images

Every project can use Google's **public images**, which cover almost every common OS: Linux distributions like Debian, Ubuntu, Rocky Linux, Red Hat Enterprise Linux and SUSE, and Windows Server. Google, the open source communities and some vendors keep them up to date, and new versions come out regularly, including when an important security fix lands. Some of them, like Red Hat, SUSE and Windows Server, are premium images: they add a license fee to the price of the VM.

By default, the boot disk is the same size as the image you picked. The Debian image is 10 GB, for example, so you get a 10 GB boot disk unless you ask for more. If you need more room, set a bigger size when you create the VM, or resize the disk later.

Images are grouped into **image families**. A family, like `debian-12` in the `debian-cloud` project, always points to its newest image that isn't deprecated. So when you create a VM from a family, you get the latest version without looking up its exact name.

You can browse them on the **Images** page of the console, or list them with `gcloud compute images list`.

### Custom images

Say you created a VM from a public image, installed your packages, configured everything and tested your app. Now you need five more VMs exactly like it. You could repeat every step five times, or you could save that boot disk as a **custom image**, and create the next VMs from it, with everything already in place.

You can create a custom image from:

- a disk, even one attached to a running VM. Stop the VM first if you can, so nothing is written to the disk while the image is taken.
- a snapshot of a disk.
- another image in your project.
- an image someone shared with you from another project.
- an image file you uploaded to Cloud Storage, like a disk exported from your own data center.

With gcloud, from a disk:

```bash
gcloud compute images create IMAGE_NAME \
    --source-disk=DISK_NAME --source-disk-zone=ZONE \
    --family=FAMILY --storage-location=LOCATION
```

- `--storage-location` is the region or multi-region where the image is kept, like `europe-west3` or `eu`. Leave it out, and Compute Engine picks the multi-region closest to the source.
- `--family` adds the image to an image family of your own. When you build a new version of the image, put it in the same family, and every VM or template that uses the family gets the new version. If the new version has a problem, deprecate it, and the family points back to the one before.
- A custom image belongs to your project, and you pay a small monthly charge to store it.

![From a public image to a custom image. A public image, debian-12 from Google's debian-cloud project, is used to create a VM, web-1. On web-1, Apache is installed, your app is configured, and it's tested and working. Then you stop it and run images create, which gives a custom image, web-server-v1, in the family web-server, stored in europe-west3. From that image you create new VMs, web-2, web-3 and web-4, which are ready on their first boot. Other sources for a custom image: a snapshot of a disk, another image in your project, an image shared from another project, and an image file you put in Cloud Storage.](images/custom-images.drawio.svg)

## Startup scripts

The usual way to set up a VM: create it, SSH into it, and run the commands that install and configure your app. That's fine once. But if you create VMs often, or need the same setup on many of them, typing the same commands every time gets old fast, and sooner or later someone misses a step.

A **startup script** does it for you. You write the commands once, attach them to the VM, and Compute Engine runs them when the VM boots. By the time you connect, everything is there. This one installs the Apache web server and puts up a page that says hello with the VM's name:

```bash
#! /bin/bash
apt-get update
apt-get install -y apache2
echo "<h1>Hello from $(hostname)</h1>" > /var/www/html/index.html
```

You attach a startup script through the VM's **metadata**, a set of key-value settings that every VM has. There are three ways:

| How | gcloud flag | Notes |
|---|---|---|
| Pass the text directly | `--metadata=startup-script='...'` | Up to 256 KB |
| From a file on your machine | `--metadata-from-file=startup-script=FILE` | Up to 256 KB. gcloud reads the file and puts its text in the metadata |
| From an object in Cloud Storage | `--metadata=startup-script-url=gs://BUCKET/FILE` | Can be bigger. One copy your whole team can use |

For the Cloud Storage option, the VM's service account (EP-04) needs permission to read that object.

Things to keep in mind:

- The script runs as **root**, so you don't need `sudo` in it.
- It runs on **every boot**, not only the first one. So write it so that running it twice does no harm. Installing a package that's already installed is fine; adding the same line to a config file on every boot isn't.
- A small program on the VM, the guest agent, reads the script from the metadata and runs it. It comes preinstalled on all public images. Images you import from outside Google Cloud need it installed first.
- Anyone who can change the script, or the Cloud Storage object it lives in, can run commands as root on your VM the next time it boots. Protect it like any code that goes to production.
- To see what the script printed, SSH into the VM and run `sudo journalctl -u google-startup-scripts.service`. To run it again without rebooting: `sudo google_metadata_script_runner startup`.

![Three ways to give a VM a startup script. Pass it directly with --metadata=startup-script, or from a file on your machine with --metadata-from-file=startup-script=startup.sh: both end up in the VM metadata key startup-script. From an object in Cloud Storage with --metadata=startup-script-url=gs://BUCKET/startup.sh: that goes in the key startup-script-url. When the VM boots, its guest agent reads the script and runs it, for example a bash script that runs apt-get update and installs apache2, then the rest of your app's setup. It runs as root, on every boot. Without it, you SSH into every VM and type the same commands, and hope nobody misses a step.](images/startup-scripts.drawio.svg)

Startup scripts and custom images do similar jobs, and they mix well. A startup script is flexible, but it runs at every boot, which takes time, and it depends on package servers being reachable. A custom image boots ready, but you have to rebuild it for every change. A common setup is to bake the heavy, slow-changing parts into a custom image, and keep a short startup script for whatever is different on each VM.

## Instance groups

Until now, every VM was a standalone VM: you create it, pick its image and its startup script, and look after it yourself. An **instance group** is a set of VMs that you manage as one. There are two kinds: managed and unmanaged.

### Instance templates

A managed group starts from an **instance template**: a saved VM configuration, with the machine type, the image, the disks, the network, labels, a startup script and the rest. It's a recipe, not a VM. Nothing runs until something uses it. For example:

- machine type `n2-standard-2`
- the Debian 12 image, or your own custom image
- a 10 GB boot disk and a 50 GB data disk
- a startup script

Two things to know about templates:

- You can't edit a template after it's created. To change something, create a new template (you can start from a copy of the old one) and switch the group to it.
- A template is either **regional**, usable only in its region, or **global**, usable anywhere. Google recommends regional templates unless you need the same template in several regions.

Templates aren't only for groups. You can also create a single VM from one, or a reservation (EP-06).

### Managed instance groups (MIGs)

A **managed instance group**, or MIG, creates and runs a set of identical VMs from one template. You say "I want 10 VMs from this template", and the MIG creates them, all with the same machine type, image and configuration. Then it keeps looking after them:

- **Autoscaling.** The group grows when load goes up and shrinks when it goes down, between a minimum and a maximum number of VMs that you set. It can follow CPU use, the traffic coming from a load balancer, a metric of your choice in Cloud Monitoring, or a schedule. When traffic climbs in the morning, VMs are added, and when it drops at night, they're removed, and you stop paying for them.
- **Automatic repair.** If a VM in the group stops, crashes, gets preempted (if it's a Spot VM) or is deleted by anyone other than the MIG, the MIG creates it again, with the same name and the same template.
- **Application-based autohealing.** A VM can be up and running while the app on it is frozen. With a **health check**, the MIG regularly calls your app, for example on a `/health` URL. If a VM keeps failing the check, the MIG recreates it.
- **Automatic updates.** To roll out a new version of your app or OS, you give the MIG a new template, and it replaces the VMs gradually, a few at a time, so the app keeps serving the whole time. This is a **rolling update**, and you control how many VMs can be replaced at once. You can also update only a few VMs first, a **canary**, and check them before updating the rest.
- **Load balancing.** A MIG can sit behind a load balancer, which spreads the traffic over all its VMs.
- **GPU VMs all at once.** Some jobs, like training an AI model, need a set number of GPU VMs together. A **resize request** asks the MIG to create all of them at the same moment, once the capacity is available, instead of some now and the rest later.

MIGs come in two shapes, by location:

- A **zonal MIG** keeps all its VMs in one zone, and holds up to 1,000 VMs.
- A **regional MIG** spreads its VMs over several zones in one region, three by default, and holds up to 2,000 VMs. If one zone goes down, the VMs in the other zones keep serving.

So a regional MIG gives you both higher availability and more room. A zonal MIG fits when the VMs have to stay in one zone, for example to be close to something zonal they depend on, or when surviving a zone failure isn't a requirement.

And in two kinds, by what happens to their data:

- A **stateless MIG** is the usual kind. Its VMs keep nothing that matters: when one is recreated, by a repair or an update, its disks are made fresh from the template. Web frontends, APIs, and workers that take jobs from a queue are good examples. Only stateless MIGs can autoscale.
- A **stateful MIG** keeps each VM's state when the VM is recreated: its name, its disks, its metadata and even its IP addresses. It's for apps like databases or old monoliths, which still get automatic repair, rolling updates and several zones.

Instance groups themselves are free. You pay for the VMs and disks in them.

![An instance template on the left: machine e2-small, image web-server, a 10 GB disk and the script startup.sh. The MIG creates every VM from this template. A regional MIG spreads identical VMs over three zones, europe-west3-a, b and c. In zone a, a new VM is added when load grows. In zone b, VMs are updated to v2 a few at a time. In zone c, a VM crashed, and the MIG recreates it. A load balancer sends traffic to all the VMs. Below, the four features: autoscaling adds VMs when load grows and removes them when it drops, between a minimum and a maximum; automatic repair brings back a VM that stops, crashes or is deleted, with the same name and template; autohealing uses a health check that calls your app and recreates the VM if the app stops answering; rolling updates replace the VMs with a new template a few at a time, so the app keeps serving. A zonal MIG holds up to 1,000 VMs in one zone; a regional MIG up to 2,000 VMs in several zones, three by default.](images/managed-instance-group.drawio.svg)

### Unmanaged instance groups

An **unmanaged instance group** is a group of VMs that you created yourself, one by one, and added to the group by hand. They don't come from a template, so they can all be different: different machine types, different images, different settings.

Think of an app whose parts need very different machines: GPU VMs that run machine learning models, high-memory VMs that transcode video, and a small general-purpose VM for the backend. No single template fits all of them. The most common reason to put VMs like these in an unmanaged group is to load-balance them: a load balancer can send traffic to the group as one backend.

What you give up, compared to a MIG, is all the automation: there's no instance template, no autoscaling, no automatic repair or autohealing, and no rolling updates. Scaling is manual: you add and remove VMs yourself. And there's no multi-zone option. All the VMs in the group must be in the same zone, VPC network and subnet. A group can hold up to 2,000 VMs.

So an unmanaged group isn't a good fit for apps that need to be highly available or to scale. It's for VMs you manage yourself and want to treat as a group.

![You create each VM yourself, then add it to the group. Inside one zone, europe-west3-a, an unmanaged instance group holds three different VMs: an e2-medium running Debian, an n2-standard-4 running Ubuntu, and an n2-highmem-8 running Windows Server. A load balancer uses the group as a backend. What you get: the VMs can all differ, the group is a target for load balancers, and it holds up to 2,000 VMs. What you don't get: no instance template, no autoscaling, no repair or autohealing, no rolling updates, and only one zone. All the VMs must be in the same zone, VPC network and subnet.](images/unmanaged-instance-group.drawio.svg)

## Choosing: standalone VMs, an unmanaged group or a MIG

A few questions about your workload, asked in order, lead you to the right option.

**1. Does it need any of these?**

- VMs with different machine types or images
- fixed IP addresses on the VMs
- control over when VMs start and stop, for example stopping them every weekend to save money
- control over VMs that fail, for example keeping a broken VM stopped to find out what went wrong
- creating and removing VMs with your own scripts or tools

If it does, a MIG would get in your way, so use **standalone VMs**. If they need to be spread over several zones for availability, keep them standalone. If they can all live in one zone and you want to put them behind a load balancer, add them to an **unmanaged instance group**.

If none of these matter, use a **MIG**, and go on to the next two questions.

**2. Is the app stateful?** If each VM holds data that has to survive when the VM is recreated, use a **stateful MIG**. If not, a **stateless MIG**, which can also autoscale.

**3. Must it keep running if a zone fails?** If yes, make it a **regional MIG**. If not, a **zonal MIG** is enough.

![A decision tree. Does the workload need any of these: VMs with different machine types or images, fixed IP addresses, control over starting and stopping VMs, control over VMs that fail, or creating VMs with your own scripts or tools? If yes: do they need to be in several zones? If yes, standalone VMs, managed one by one and spread over zones; if no, an unmanaged instance group in one zone, often behind a load balancer. If the answer to the first question is no, use a MIG and ask: is the app stateful? If yes, a stateful MIG, which keeps each VM's disks, name and IPs; if no, a stateless MIG, whose disks come from the template and which can autoscale. Then, must it keep running if a zone fails? If yes, a regional MIG, in several zones with up to 2,000 VMs; if no, a zonal MIG, in one zone with up to 1,000 VMs.](images/choose-deployment.drawio.svg)

## Try it

You need a project with the Compute Engine API turned on, like the one from EP-02. Everything below uses small `e2-small` VMs in `europe-west3`, and costs a few cents if you clean up at the end.

List the disk types you can use in a zone. You'll see the Persistent Disk types, `local-ssd`, and the Hyperdisk types offered there:

```bash
gcloud compute disk-types list --filter="zone:europe-west3-a"
```

Find the newest image in the `debian-12` family, and its size. It prints the image's name and `10`, so a VM made from it gets a 10 GB boot disk by default:

```bash
gcloud compute images describe-from-family debian-12 \
    --project=debian-cloud --format="value(name, diskSizeGb)"
```

Now build a small web server. Save the startup script from above in a file called `startup.sh`. On Windows, save it with LF line endings (in VS Code, click `CRLF` in the status bar and pick `LF`): Linux can't run a script with Windows line endings. Then create a VM with it:

```bash
gcloud compute instances create web-1 \
    --zone=europe-west3-a --machine-type=e2-small \
    --image-family=debian-12 --image-project=debian-cloud \
    --metadata-from-file=startup-script=startup.sh
```

Give it a minute to boot and run the script, then fetch the page from inside the VM. The first time, gcloud creates an SSH key for you. (You can also click **SSH** next to the VM in the console and run `curl -s localhost` there.)

```bash
gcloud compute ssh web-1 --zone=europe-west3-a --command="curl -s localhost"
```

It prints `<h1>Hello from web-1</h1>`.

Turn that boot disk into a custom image. Stop the VM first, so nothing is written to the disk while the image is taken. The boot disk has the same name as the VM:

```bash
gcloud compute instances stop web-1 --zone=europe-west3-a

gcloud compute images create web-server-v1 \
    --source-disk=web-1 --source-disk-zone=europe-west3-a \
    --family=web-server --storage-location=europe-west3
```

Next, a regional instance template that uses the `web-server` family. Apache is already in the image, so the template's startup script has only one job: write a page with each VM's own name, on every boot. (The image doesn't carry `web-1`'s startup script along: that lives in `web-1`'s metadata, not on its disk.)

```bash
gcloud compute instance-templates create web-template \
    --instance-template-region=europe-west3 \
    --machine-type=e2-small --image-family=web-server \
    --metadata=startup-script='echo "<h1>Hello from $(hostname)</h1>" > /var/www/html/index.html'
```

Create a regional MIG with two VMs from that template. Replace `PROJECT_ID` with your project's ID:

```bash
gcloud compute instance-groups managed create web-mig \
    --region=europe-west3 --size=2 \
    --template=projects/PROJECT_ID/regions/europe-west3/instanceTemplates/web-template
```

List its VMs. Their names start with `web-mig-`, and they're in different zones:

```bash
gcloud compute instance-groups managed list-instances web-mig --region=europe-west3
```

Check one of them, using a name and a zone from that list. It says hello with its own name:

```bash
gcloud compute ssh VM_NAME --zone=ZONE --command="curl -s localhost"
```

Now break something. Delete one of the group's VMs yourself, as if it had died:

```bash
gcloud compute instances delete VM_NAME --zone=ZONE
```

Run `list-instances` again after a minute or two. The MIG noticed, and the VM is back, with the same name.

Turn on autoscaling: between 2 and 4 VMs, adding VMs when the average CPU use goes over 60%. With no traffic, the group stays at 2:

```bash
gcloud compute instance-groups managed set-autoscaling web-mig \
    --region=europe-west3 \
    --min-num-replicas=2 --max-num-replicas=4 \
    --target-cpu-utilization=0.6
```

Clean up, in this order. Deleting the group deletes its VMs; then the template, the image and the first VM:

```bash
gcloud compute instance-groups managed delete web-mig --region=europe-west3
gcloud compute instance-templates delete web-template --region=europe-west3
gcloud compute images delete web-server-v1
gcloud compute instances delete web-1 --zone=europe-west3-a
```

## Recap

- Every VM has a boot disk with its OS, and you can add more disks for data.
- Durable disks, Persistent Disk and Hyperdisk, reach the VM over the network. The data outlives the VM, and you can detach them, move them and take snapshots. Local SSD sits in the host: it's the fastest, but its data is lost when the VM stops or is deleted.
- Persistent Disk types, from cheaper to faster: standard (HDD), balanced, SSD and extreme. Their performance grows with their size.
- Hyperdisk is the newer generation. Google recommends it where your machine series supports it, the newest series only take Hyperdisk, and you set its performance separately from its size.
- A zonal disk lives in one zone. A regional disk is copied synchronously to two zones, so it survives a zone failure, and it costs twice as much.
- A disk can be shared in read-only mode, or in multi-writer mode on Hyperdisk Balanced, but never with one VM writing while the others read.
- An OS image is a template for a boot disk. Public images cover the common Linux distributions and Windows Server, image families point to the latest version, and the boot disk is the image's size by default.
- A custom image saves a boot disk you've set up, so new VMs start ready. Keep its versions in your own image family.
- A startup script, passed directly, from a file or from Cloud Storage, runs as root on every boot.
- An instance template is a saved VM configuration that can't be edited. A MIG creates identical VMs from it, with autoscaling, automatic repair, autohealing, rolling updates and load balancing.
- A zonal MIG holds up to 1,000 VMs in one zone, and a regional MIG up to 2,000 in several zones. Stateless MIGs can autoscale; stateful MIGs keep each VM's disks, name, metadata and IPs.
- An unmanaged group holds VMs you created yourself, which can all differ, in one zone, usually to load-balance them. It has none of a MIG's automation.
- If you need a mix of VMs, fixed IPs or your own control over the VMs, use standalone VMs or an unmanaged group. Otherwise, a MIG: stateful or stateless, zonal or regional.

## Test yourself

1. A batch job needs very fast scratch space, and the data can be thrown away when the job ends. Which disk would you use?
2. What happens to the data on a Local SSD when you reboot the VM? And when you stop it?
3. Which Persistent Disk type would you pick for the boot disk of an ordinary web server?
4. Your Persistent Disk is too slow, but it has plenty of free space. What can you do?
5. You're creating a C4 VM. Can you give it a `pd-balanced` disk?
6. A database must survive its zone going down, without losing writes that already finished. Which kind of disk would you use, and what do you do when the zone fails?
7. Can VM A write to a disk while VMs B and C read from it?
8. You create a VM from the `debian-12` image family without choosing a disk size. How big is its boot disk?
9. Name three sources you can create a custom image from.
10. Your startup script appends a line to a config file. After a few reboots, the line is in the file five times. Why?
11. The web server on one VM of a MIG has frozen, but the VM itself is still running. What notices, and what happens next?
12. What's the difference between a zonal MIG and a regional MIG?
13. Can a stateful MIG autoscale?
14. You have three existing VMs with different machine types in one zone, and you want a load balancer to send traffic to all of them. What do you use?
15. Your team stops its VMs every Friday evening and starts them on Monday, to save money. MIG or standalone VMs?

<details>
<summary>Answers</summary>

1. A Local SSD. It's the fastest, and losing the data is fine here.
2. It survives a reboot. When you stop the VM, the data is lost by default.
3. Balanced (`pd-balanced`), the usual choice for boot disks and most workloads.
4. Make the disk bigger. Persistent Disk performance grows with size, up to the VM's limits. Or move to a faster type, like SSD Persistent Disk, or to Hyperdisk, where you set the performance directly.
5. No. C4 only supports Hyperdisk, so you'd use Hyperdisk Balanced.
6. A regional disk: regional Persistent Disk, or Hyperdisk Balanced High Availability. Every write is copied synchronously to two zones. When the VM's zone fails, you force-attach the disk to a VM in the other zone.
7. No. In read-only mode, none of the VMs can write. In multi-writer mode, all of them can, and that needs software built for shared disks.
8. The same size as the image: 10 GB.
9. Any three of: a disk, a snapshot, another image in your project, an image shared from another project, and an image file in Cloud Storage.
10. Startup scripts run on every boot, not only the first. The script should check whether the line is already there before adding it.
11. A health check, if the MIG has autohealing set up. The VM keeps failing the check, so the MIG recreates it.
12. A zonal MIG keeps its VMs in one zone and holds up to 1,000. A regional MIG spreads them over several zones of a region, three by default, holds up to 2,000, and keeps serving if one zone fails.
13. No. Autoscaling is only for stateless MIGs.
14. An unmanaged instance group with the three VMs in it, used as a backend of the load balancer.
15. Standalone VMs. Control over starting and stopping the VMs is one of the reasons not to use a MIG.

</details>

## Next

[EP-08: Cloud Storage buckets, storage classes and lifecycle management](../EP-08-Cloud-Storage-Buckets-Objects-Classes-and-Lifecycle-Management/README.md).

---

<sub>Useful links: [Choose a disk type](https://docs.cloud.google.com/compute/docs/disks) · [Persistent Disk](https://docs.cloud.google.com/compute/docs/disks/persistent-disks) · [Hyperdisk](https://docs.cloud.google.com/compute/docs/disks/hyperdisks) · [Local SSD](https://docs.cloud.google.com/compute/docs/disks/local-ssd) · [Regional disks](https://docs.cloud.google.com/compute/docs/disks/high-availability-regional-persistent-disk) · [Sharing disks between VMs](https://docs.cloud.google.com/compute/docs/disks/sharing-disks-between-vms) · [OS images](https://docs.cloud.google.com/compute/docs/images) · [Custom images](https://docs.cloud.google.com/compute/docs/images/create-custom) · [Startup scripts on Linux](https://docs.cloud.google.com/compute/docs/instances/startup-scripts/linux) · [Instance templates](https://docs.cloud.google.com/compute/docs/instance-templates) · [Instance groups](https://docs.cloud.google.com/compute/docs/instance-groups) · [Stateful MIGs](https://docs.cloud.google.com/compute/docs/instance-groups/stateful-migs) · [Autoscaling](https://docs.cloud.google.com/compute/docs/autoscaler) · [Choosing a deployment strategy](https://docs.cloud.google.com/compute/docs/choose-compute-deployment-option)</sub>
