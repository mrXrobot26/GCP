# EP-08: Cloud Storage Buckets, Storage Classes and Lifecycle Management

**English** | [عربي](README.ar.md)

In EP-07 we looked at disks. A disk is the right place for an operating system or a database, but it's a poor place for a million product photos. You'd have to keep a VM running just to serve them, guess how much space you need, and make the disk bigger every time you run out.

Files like photos, videos, reports, logs and backups belong in **Cloud Storage**, Google Cloud's object storage. We met it briefly in EP-01 and made a bucket in EP-05. This part explains it properly: what buckets and objects are, where your data is kept, what you pay for, the four storage classes, how to move old data to cheaper classes automatically, and who can reach your files.

## Block storage and object storage

A disk is **block storage**. The VM sees a raw drive, puts a file system on it, and can change a few bytes in the middle of a file thousands of times a second. That's what operating systems and databases need.

Cloud Storage is **object storage**. There's no drive and nothing to mount. You send a whole file over HTTPS, and it's kept under a name. Later, anyone with permission asks for that name and gets the file back.

| | Disk (block storage) | Cloud Storage (object storage) |
|---|---|---|
| Good for | Operating systems, databases | Photos, videos, backups, logs, reports, any kind of file |
| How you reach it | Through a VM it's attached to | Over HTTPS, from anywhere, no VM needed |
| Changing a file | Any part of it, in place | You upload the whole file again |
| Size | You choose it, and pay for all of it | No limit, and you pay for what you store |
| Where it lives | A zone, or two zones | A region, or several regions |

Most apps use both. The database sits on a disk and keeps the product's name, its price and the path of its photo. The photo itself sits in Cloud Storage.

## Objects and buckets

Every file you store is an **object**. An object has two parts: its **data**, the file itself, and its **metadata**, a list of facts about it, like its name, size, type and storage class.

Objects live in **buckets**. A bucket is a container that you create inside a project.

![A project, my-shop, with two buckets: my-shop-images, holding logo.png, products/42.jpg and products/43.jpg, and my-shop-backups, holding two database dumps and orders.csv. The address of one object is gs://my-shop-images/products/42.jpg: the bucket name, my-shop-images, is unique across all of Google Cloud, and the object name, or key, products/42.jpg, is unique inside its bucket. An object is made of data, the file itself, up to 5 TiB in any format, and metadata: its name, size, type, storage class and creation date. There are no real folders here: products/ is just the first part of the object's name.](images/buckets-and-objects.drawio.svg)

About buckets:

- **The name is unique across all of Google Cloud**, not only in your project. If someone in the world already has a bucket called `photos`, you can't use that name. Names are lowercase letters, numbers, dashes, underscores and dots, from 3 to 63 characters.
- Bucket names aren't secret. Anyone can check whether a name is taken, so don't put private information in one.
- You can't rename a bucket. You create a new one and move the objects over.
- There's no limit on how much a bucket holds, or on how many buckets you have. An empty bucket costs nothing.
- You can't put a bucket inside another bucket.

About objects:

- **The name**, also called the key, is unique inside its bucket. If you upload a file with a name that's already there, the new object replaces the old one.
- One object can be up to 5 TiB.
- Objects can't be edited in place. To change a file, you upload the new version under the same name.
- **There are no real folders.** In `products/42.jpg`, the slash is just a character in the name. The console shows `products` as a folder to make browsing easier. If you need real folders, for big data jobs for example, you can turn on *hierarchical namespace* when you create the bucket.

## Where your data is kept

When you create a bucket, you choose its location, and there are three kinds:

- **Region.** Your data stays in one region, like `europe-west3`, copied to at least two of its zones. If a zone goes down, the bucket keeps working. If the whole region goes down, you can't reach your data until it's back.
- **Dual-region.** Your data is kept in two regions, and you know exactly which two. Some pairs come ready-made, like `eur4`, which is the Netherlands and Finland, and you can also pick your own pair on the same continent. If one region goes down, the bucket keeps serving from the other, and you don't have to do anything.
- **Multi-region.** You pick a large area, `EU`, `US` or `ASIA`, and Google keeps your data in at least two regions inside it. You don't choose which ones. It also survives losing a whole region.

![Three kinds of bucket location. Region, for example europe-west3: copies in at least two zones of one region, keeps working through a zone going down, about 23 dollars for 1 TB of Standard per month, good for VMs and data in the same region, which is fast and has no network charge between them. Dual-region, for example eur4: two regions, the Netherlands and Finland, and you choose which two; keeps working through a whole region going down; about 44 dollars; good for critical data with VMs in both regions, and for disaster recovery. Multi-region, EU, US or ASIA: two regions or more, and Google chooses which; keeps working through a whole region going down; about 26 dollars; good for content for users spread over a continent or the world. In dual-region and multi-region, copying to the other region costs 0.02 dollars per GB.](images/bucket-locations.drawio.svg)

You might expect multi-region to be the most expensive and the most available, since it has the biggest name. It's neither. Dual-region and multi-region have the same availability, and the dual-region costs the most, because you're paying for full storage in two regions that you picked yourself.

The copy to the second region isn't instant. The upload succeeds once your data is safe in one region, and the copy follows, usually within minutes and almost always within an hour. If that's too slow, dual-regions have an option called **turbo replication**, which finishes the copy within 15 minutes, for a higher price.

To choose, ask yourself:

1. **Where are the VMs and the users?** If your VMs do most of the reading, put the bucket in their region. It's the fastest, and traffic between them is free.
2. **How critical is the data?** Can the app wait for a few hours if a region goes down? If it can't, go for a dual-region or a multi-region.
3. **How much speed do you need?** In a multi-region, you don't know which region the data comes from, so the speed can vary.
4. **What can you pay?** One region is the cheapest.

Choose carefully, because location isn't a setting you can just switch later. You usually end up creating a new bucket and moving everything into it.

## What you pay for

![Your app uploads to a bucket, and users on the internet download from it. Four charges, numbered. 1, Storage: every GB you keep, for as long as you keep it; it depends on the storage class and the bucket's location. 2, Operations: every request, like upload, copy, list and read; half a cent per 1,000 uploads in Standard, more in colder classes, and deletes are free. 3, Data retrieval: every GB you read from the colder classes; free for Standard, then up to 0.05 dollars per GB for Archive. 4, Network: every GB that leaves Google Cloud; about 0.12 dollars per GB to most of the internet, and free to a VM in the bucket's own region. The upload is charged for operations only, and is free to send in. The download is charged for operations, retrieval and network. Dual-region and multi-region buckets add one more: copying every GB you write to the other region.](images/what-you-pay.drawio.svg)

There are four things on the bill:

1. **Storage**: every GB you keep, for as long as you keep it.
2. **Operations**: every request, like uploading, copying, listing or reading. These are tiny amounts, and they only matter with millions of requests. Deleting is free.
3. **Data retrieval**: every GB you read from one of the colder storage classes. Reading from Standard is free.
4. **Network**: every GB that leaves Google Cloud, for example when someone downloads a file over the internet. Uploading is free, and so is reading from a VM in the bucket's region.

People are often surprised by the fourth one. Keeping 1 TB for a month costs about $23, but if users download that 1 TB once over the internet, it's around $120. That's one more reason to put a CDN in front of popular files (EP-01).

And one that's easy to miss: **deleted objects still cost money for a while**. By default, Cloud Storage keeps deleted objects for 7 days, so you can restore them if you deleted something by mistake. This is called **soft delete**, and you pay for storing those objects until the 7 days are over. If a bucket only holds temporary files, you can turn it off.

## Storage classes

Not all data is used the same way. Take an online shop:

- **Active data**: product photos, videos, config files. People open them all day.
- **Data you look at now and then**: sales reports, logs of what users did, recent backups. Someone opens them once a month, maybe.
- **Archived data**: photos from a campaign that ended, old contracts, records you have to keep by law. Nobody opens them, but you can't delete them.

Why pay the same price for all three? You don't have to. Every object has a **storage class**, and there are four:

![Four storage classes, with approximate prices for a bucket in europe-west3. Standard, read often: product photos, videos people are watching, config files; 23 dollars to keep 1 TB for a month, reading is free, no minimum storage. Nearline, read once a month or less: last month's sales reports, logs, recent backups; 13 dollars, 10 dollars to read 1 TB, 30 days minimum. Coldline, read once a quarter or less: older logs, and backups you hope you won't need; 6 dollars, 20 dollars to read 1 TB, 90 days minimum. Archive, read less than once a year: old contracts, records you must keep by law; 2.50 dollars, 50 dollars to read 1 TB, 365 days minimum. Towards Standard, data costs more to keep and less to read. Towards Archive, it costs less to keep and more to read. Every class opens a file in milliseconds, Archive included.](images/storage-classes.drawio.svg)

| Class | For data you read | 1 TB for a month | Reading 1 TB | Minimum storage |
|---|---|---|---|---|
| Standard | Often | about $23 | Free | None |
| Nearline | Once a month or less | about $13 | about $10 | 30 days |
| Coldline | Once a quarter or less | about $6 | about $20 | 90 days |
| Archive | Less than once a year | about $2.50 | about $50 | 365 days |

These prices are for `europe-west3`. They differ a little from one location to another and change over time, so check the [pricing page](https://cloud.google.com/storage/pricing) before you plan around them. "Reading" here is only the retrieval charge. If the data leaves Google Cloud, the network charge comes on top.

So it's a trade: **the cheaper it is to keep, the more it costs to read**. Look at Nearline. It saves you $10 per TB every month, and reading that TB once costs $10. Read everything once a month and you've saved nothing. Read it less often and you're ahead. That's where the "once a month" in the table comes from.

What *doesn't* change between the classes: every one of them gives you the file in milliseconds. Archive in Cloud Storage isn't a tape you wait hours for. The durability is the same too, 99.999999999% (eleven nines) a year. Only the availability is a bit lower in the three colder classes.

### Minimum storage duration

Nearline, Coldline and Archive come with a minimum storage time. You can delete an object before that, but you'll be charged as if it had stayed until the end.

Upload a file to Archive and delete it the next day, and you pay for 365 days. Do the same in Standard, and you pay for one day. So don't put short-lived files in a cold class, however cheap it looks.

### Choosing the class

The class belongs to the **object**, not the bucket, so one bucket can hold objects of all four classes. What the bucket has is a **default class**, used for every upload that doesn't ask for something else. It's Standard unless you change it, and changing it later affects new objects only.

You can upload straight to a class:

```bash
gcloud storage cp backup.tar gs://BUCKET_NAME --storage-class=COLDLINE
```

Or change the class of an object that's already there:

```bash
gcloud storage objects update gs://BUCKET_NAME/backup.tar --storage-class=ARCHIVE
```

Be careful with that second command. It rewrites the object, and for the bill, a rewrite is a read plus a delete: you pay the retrieval charge, and if the object hasn't finished its minimum time in the old class, you pay for the rest of it.

(There's also a fifth class, Rapid, for AI and analytics jobs that need very high speed. It only works in a special kind of bucket that lives in one zone, so you can ignore it for now.)

## Moving old data automatically

Most data starts hot and cools down. A new product video is watched all week. A month later hardly anyone opens it, and after a year nobody does. It started in the right class, but it's no longer in the right class, and you're not going to go through your files every month and move them by hand.

There are two ways to make Cloud Storage do it: lifecycle rules, where you decide when objects move, and Autoclass, where Google decides.

### Lifecycle rules

**Object Lifecycle Management** is a set of rules that you put on a bucket. Each rule has an **action** and one or more **conditions**. When an object meets all the conditions of a rule, Cloud Storage does the action for you.

![An object's life under four lifecycle rules. It's uploaded to Standard on day 0, moves to Nearline on day 30, to Coldline on day 90, to Archive on day 365, and is deleted on day 730. The rules, set on the bucket: age 30, SetStorageClass NEARLINE; age 90, SetStorageClass COLDLINE; age 365, SetStorageClass ARCHIVE; age 730, Delete. Good to know: age counts from the upload, not from the last read; rules also cover objects already in the bucket; rules only move objects to a colder class, never back to a warmer one; a new or changed rule can take up to 24 hours; each move costs one operation per object. You choose the steps and the days, and going straight from Standard to Archive, or to Delete, is fine too.](images/lifecycle.drawio.svg)

The rules in the picture look like this in a file:

```json
{
  "rule": [
    {
      "action": {"type": "SetStorageClass", "storageClass": "NEARLINE"},
      "condition": {"age": 30}
    },
    {
      "action": {"type": "SetStorageClass", "storageClass": "COLDLINE"},
      "condition": {"age": 90}
    },
    {
      "action": {"type": "SetStorageClass", "storageClass": "ARCHIVE"},
      "condition": {"age": 365}
    },
    {
      "action": {"type": "Delete"},
      "condition": {"age": 730}
    }
  ]
}
```

And you put them on the bucket with:

```bash
gcloud storage buckets update gs://BUCKET_NAME --lifecycle-file=lifecycle.json
```

You can also build the same rules in the console, in the bucket's **Lifecycle** tab.

You don't need all four steps. Temporary files might have a single rule that deletes them after 7 days. Logs might go from Standard straight to Archive. And besides the age, a rule can look at the start or the end of the object's name (`logs/`, `.tmp`), its size, its current class or its creation date.

A few things to know before you rely on them:

- **Age counts from the day of the upload**, not from the last time someone read the object. A rule moves a 30-day-old file even if a thousand people opened it yesterday.
- **Rules apply to objects already in the bucket too**, not only to new ones. Add a rule that deletes after 365 days to an old bucket, and everything older than a year goes. Try new rules on a test bucket first.
- **The file replaces all the rules on the bucket.** If you're adding a rule, the file has to include the old ones too.
- **Nothing happens right away.** A change can take up to 24 hours to apply, and very large buckets take longer.
- **Rules only move objects to colder classes.** They never bring one back to Standard.
- **If two rules match at once**, Delete wins over moving, and the colder class wins over the warmer one.

#### Lifecycle rules and the minimum duration

Moving an object with a lifecycle rule is cheaper than changing its class yourself. There's no retrieval charge and no early deletion charge, and the time it already spent counts towards the minimum of the new class.

Deleting is different. If a rule deletes an object from a cold class before its minimum is over, you pay for the rest. So check the age in your Delete rule. In the example above, objects are deleted on day 730, long after the 365 days that Archive asks for, so there's nothing extra to pay.

Each move also counts as one operation per object, at the price of the new class. For large files you'll never notice. For tiny ones it adds up: moving a million files of 10 KB to Archive costs about $50, and all of them together cost about $0.23 a month in Standard. To leave small files out, add the `sizeAboveBytes` condition to the rule.

### Autoclass

Lifecycle rules work well when you can predict how your data is used. Sometimes you can't. On a site where users upload videos, one video is forgotten in a day and another comes back to life two years later.

For that there's **Autoclass**. You turn it on for the bucket, and Google watches each object and moves it based on when it was **last read**:

![Autoclass. Every object starts in Standard. After 30 days without being read, it moves to Nearline, and stops there by default. If you set Archive as the last class, it goes on to Coldline after 90 days without a read, and to Archive after 365. As soon as someone reads the object, it goes back to Standard. Below, a comparison. Lifecycle rules: you set the days, by the object's age, best when you know how your data is used, like logs nobody opens after a month. Autoclass: Google watches every object and moves it for you, best when you can't tell what will be read, and when. Objects under 128 KiB always stay in Standard.](images/autoclass.drawio.svg)

- Every object starts in Standard, even if the upload asked for another class.
- If nobody reads it for 30 days, it moves to Nearline. **By default it stops there.** If you want objects to go on to Coldline after 90 days and Archive after 365, set Archive as the last class when you turn Autoclass on.
- When someone reads an object, it goes straight back to Standard, whatever class it was in.
- Objects smaller than 128 KiB always stay in Standard.

On a bucket with Autoclass, there are no retrieval or early deletion charges. Instead, you pay a small fee for the watching: $0.0025 a month for every 1,000 objects. If you turn it on for a bucket that already has data, there's also a one-time charge to bring everything under it.

Side by side:

| | Lifecycle rules | Autoclass |
|---|---|---|
| Who decides | You | Google |
| Based on | The object's age, name, size and so on | When it was last read |
| Moves back to Standard | Never | Yes, on the next read |
| Can delete objects | Yes | No |
| Best when | You know how your data is used | You can't predict it |

You can't use both to move objects in the same bucket. But you can have Autoclass move them, and a lifecycle rule that only deletes them when they get old.

## Who can reach your files

Leaked buckets have been behind a long list of data breaches, and usually it wasn't a clever attack. Someone made a bucket public by mistake. So let's go through the controls one by one.

### Public access prevention

**Public access prevention** is a lock on the bucket. While it's on, nobody can open the bucket to the internet, not even an owner who does it by accident. Any attempt to give a role to `allUsers` or `allAuthenticatedUsers` (EP-03) is refused, and any such access that was there before stops working.

The console turns it on by default when you create a bucket. `gcloud` doesn't, so add `--public-access-prevention` yourself.

Some buckets are meant to be public, like one that holds the images of a public website. Making a bucket public takes two steps, on purpose:

1. Turn public access prevention off for that bucket.
2. Give `allUsers` the Storage Object Viewer role on it.

Now everything in that bucket can be opened by anyone, at `https://storage.googleapis.com/BUCKET_NAME/OBJECT_NAME`. And since Storage Object Viewer also lets people list the objects, they can see the names of all your files too. Keep public files in a bucket of their own, with nothing else in it. If your company has its own rules for the whole organization, they may block this completely.

### Uniform bucket-level access

With the bucket closed to the world, you decide who gets in. The recommended way is **uniform bucket-level access**: permissions come from IAM only, you set them on the bucket, and they apply to every object in it.

It's the IAM you already know from EP-03: a principal, a role, and the bucket as the resource. These are the roles you'll use most:

| Role | What it allows |
|---|---|
| Storage Object Viewer | List and read objects |
| Storage Object Creator | Upload new objects, but not read, replace or delete them |
| Storage Object User | Read, upload, replace and delete objects |
| Storage Admin | Everything, including the bucket and its permissions |

For example, to let a group read everything in a bucket:

```bash
gcloud storage buckets add-iam-policy-binding gs://BUCKET_NAME \
    --member=group:GROUP_EMAIL --role=roles/storage.objectViewer
```

### Fine-grained access

The other option is **fine-grained access**. Here IAM still works on the bucket, and on top of it each object can have its own list of who can reach it, called an **access control list**, or ACL. ACLs are the old system, from before Cloud Storage used IAM.

It sounds handy: one file in the bucket needs different permissions, so you give it an ACL. The trouble is that you now have two systems that don't know about each other, and **either one is enough to let someone in**. You look at the bucket's IAM policy, see only your team there, and feel safe. Meanwhile, an ACL that someone put on one object last year is letting an outsider read it.

![Three ways access is controlled. Public access prevention, on: allUsers hits a wall; nobody can open the bucket to the internet, not even by mistake, a role or an ACL for allUsers is refused, and one that was there before stops working. Uniform access, recommended: the team has an IAM role on the bucket, Storage Object Viewer, which gives the same access to every object in it; one system, one answer. Fine-grained access, the old way: the team has an IAM role on the bucket, and one object, b.jpg, also has an ACL that gives a partner READER; two systems, and either one can let people in, so the partner can read b.jpg and the bucket's IAM policy doesn't show it. If one object needs different access, put it in another bucket: buckets cost nothing, and you pay for what's in them.](images/access-control.drawio.svg)

So use uniform access. If some files need different permissions, put them in a **different bucket**. An extra bucket costs nothing, since you only pay for what's in it. (With uniform access, you can also make a *managed folder*, which is a part of the bucket with its own IAM roles.)

If you turn uniform access on for an existing bucket, the ACLs stop working, so first check that nobody depends on them. You have 90 days to change your mind, and after that it's permanent.

### Signed URLs

IAM works for people and apps that have an account. What about a customer of your shop who wants to download their invoice? They don't have a Google account in your project, and you can't make the invoices public.

This is what a **signed URL** is for: a link to one object, for one action, that works for a limited time. Your app checks that the customer is who they say they are, creates the link, and hands it over. The customer downloads the file straight from Cloud Storage, and the bucket stays private.

```bash
gcloud storage sign-url gs://BUCKET_NAME/invoices/1001.pdf --duration=10m \
    --impersonate-service-account=SA_EMAIL
```

The link is signed by a service account, and it can't do more than that account can. Here the service account needs to be able to read the object, and you need the Service Account Token Creator role on it, as in EP-04. In a real app, the code does the same thing with the Cloud Storage library.

Keep in mind:

- **Anyone who has the link can use it**, whether or not they're the person you made it for. Make it as short as the job allows. The maximum is 7 days, or 12 hours with the command above.
- It can allow a download or an upload.
- It works even when public access prevention is on, because you gave that access on purpose.

### Signed policy documents

A signed URL for uploading says where the file goes, but it doesn't let you control much about the file. If visitors to your website upload photos through a form, you want to be sure you're not getting a 50 GB video.

A **signed policy document** goes inside the upload form and lists the conditions that the upload has to meet: the file type, the smallest and largest size, what the name starts with, and when the form expires. If the upload breaks any of them, Cloud Storage refuses it.

![Two ways to give access without an account. Signed URL, one object for a short time: 1, a customer with no Google account asks your app for their invoice; 2, the app checks the customer, signs a URL as its service account, and sends back a URL that works for 10 minutes; 3, the customer downloads invoices/1001.pdf straight from the private bucket. After 10 minutes the same URL is refused, and until then, anyone who has it can use it. Signed policy document, what a visitor may upload: a visitor uses an upload form on your website with the signed document inside; the document says the bucket is my-shop-reviews, the name starts with photos/, the type is image/jpeg, the size is 1 byte to 5 MB, and it's valid until 14:30 today; the file reaches the bucket only if it fits all of them. Both tools keep the bucket itself private.](images/signed-url.drawio.svg)

In short: IAM for your team and your apps, signed URLs for giving someone one file, and signed policy documents for letting visitors upload through a form.

## Try it

You need a project with billing on, like the one from EP-02. Everything here costs well under a cent. Replace `BUCKET_NAME` with a name of your own, like `PROJECT_ID-ep08`.

Create a bucket in one region, with uniform access and public access prevention:

```bash
gcloud storage buckets create gs://BUCKET_NAME --location=europe-west3 \
    --uniform-bucket-level-access --public-access-prevention
```

See how it's set up. Look for the location, the default class (`STANDARD`), and soft delete, which is on although you never asked for it:

```bash
gcloud storage buckets describe gs://BUCKET_NAME
```

Upload the same small file twice, once as it is and once as Nearline:

```bash
echo "hello from EP-08" > hello.txt
gcloud storage cp hello.txt gs://BUCKET_NAME/notes/new.txt
gcloud storage cp hello.txt gs://BUCKET_NAME/notes/old.txt --storage-class=NEARLINE
```

List the bucket. You'll see `notes/`, which looks like a folder:

```bash
gcloud storage ls gs://BUCKET_NAME
```

Now list the objects themselves. There's no folder, only two objects whose names start with `notes/`, in two different classes:

```bash
gcloud storage objects list "gs://BUCKET_NAME/**" --format="table(name, storage_class, size)"
```

Try to make the bucket public:

```bash
gcloud storage buckets add-iam-policy-binding gs://BUCKET_NAME \
    --member=allUsers --role=roles/storage.objectViewer
```

It fails with a 412 error, because public access prevention is on.

Next, save the rules from the lifecycle section in a file called `lifecycle.json`, put them on the bucket, and read them back:

```bash
gcloud storage buckets update gs://BUCKET_NAME --lifecycle-file=lifecycle.json
gcloud storage buckets describe gs://BUCKET_NAME --format="json(lifecycle_config)"
```

Nothing will move today, since your objects are a few minutes old. You can see the same rules in the console, in the bucket's **Lifecycle** tab.

Clean up. This deletes the objects and then the bucket:

```bash
gcloud storage rm --recursive gs://BUCKET_NAME
```

You deleted `old.txt` on its first day, so you'll be charged for 30 days of Nearline. For 17 bytes, that's nothing. For 17 TB, it would be over $200.

## Recap

- Disks are block storage, for operating systems and databases. Cloud Storage is object storage, for files of any kind, reached over HTTPS with no VM.
- An object is a file plus its metadata, up to 5 TiB. Objects live in buckets, and buckets live in a project. Bucket names are unique across all of Google Cloud, and object names are unique inside their bucket.
- There are no real folders. The slash is part of the name.
- A region bucket survives a zone going down. Dual-region and multi-region buckets survive a whole region going down. In a dual-region you choose the two regions, and it costs the most.
- You pay for storage, operations, data retrieval and network. Deleted objects are kept and billed for 7 more days by default.
- The four classes are Standard, Nearline, Coldline and Archive. The colder the class, the cheaper it is to keep and the more it costs to read. All of them answer in milliseconds.
- Nearline, Coldline and Archive have a minimum storage time: 30, 90 and 365 days. Delete earlier and you still pay for all of it.
- Lifecycle rules move or delete objects by age, name, size and more. Age counts from the upload, rules also cover the objects already there, and objects only move to colder classes.
- Autoclass moves each object by when it was last read, and brings it back to Standard on the next read. By default it goes no further than Nearline.
- Keep public access prevention on, use uniform bucket-level access, and give roles with IAM. If some files need different access, put them in another bucket.
- A signed URL gives anyone who has it access to one object for a limited time, up to 7 days. A signed policy document controls what visitors can upload through a form.

## Test yourself

1. Your app stores its database and its users' photos. Which one goes on a disk, and which one goes in Cloud Storage?
2. You try to create a bucket called `images`, and you're told the name isn't available, but there's no such bucket in your project. Why?
3. Is `2026/reports/jan.pdf` inside a folder called `reports`?
4. All your VMs are in `europe-west3`, and they read a lot of data from a bucket. Which kind of location would you choose?
5. A whole region goes down. Which buckets keep working?
6. Which costs more per GB, a dual-region or a multi-region?
7. You keep 1 TB in Standard, and users download all of it once a month over the internet. Which part of the bill is bigger?
8. Backups that you read once a year, if ever, and keep for three years. Which class?
9. You put a file in Archive because it's the cheapest, and delete it after a week. How many days do you pay for?
10. Does it take hours to get a file back from Archive?
11. A lifecycle rule moves objects to Nearline at age 30. A file is 31 days old, and people open it every day. What happens to it?
12. A lifecycle rule moves a file from Nearline to Coldline after only 20 days in Nearline. Do you pay for the 10 days that are left?
13. With Autoclass on and the default settings, nobody reads an object for a year. Which class is it in? What happens when someone opens it?
14. The bucket's IAM policy only has your team in it, but an outsider can read one of the files. How can that be?
15. A customer needs to download one private file, and has no Google account. What do you give them?
16. Public access prevention is on. Does a signed URL still work?

<details>
<summary>Answers</summary>

1. The database goes on a disk, since it changes small parts of its files all the time. The photos go in Cloud Storage.
2. Bucket names are unique across all of Google Cloud, and someone else already has that one.
3. No. There are no folders, only an object whose whole name is `2026/reports/jan.pdf`. The console just shows it as folders. (Unless the bucket has hierarchical namespace turned on.)
4. A region bucket in `europe-west3`. It's the fastest for those VMs, the traffic between them is free, and it's the cheapest.
5. Dual-region and multi-region buckets, and region buckets in other regions.
6. The dual-region.
7. The network. Keeping 1 TB costs about $23 a month, and sending it out over the internet costs about $120.
8. Archive. They're rarely read, and they stay much longer than the 365-day minimum.
9. 365 days.
10. No. All the classes answer in milliseconds. What's different about Archive is the price of reading.
11. It moves to Nearline anyway, because age counts from the upload. From then on, every read has a retrieval charge. Autoclass would have kept it in Standard.
12. No. When a lifecycle rule changes the class, there's no early deletion charge, and those 20 days count towards Coldline's 90. If you had changed the class yourself, you'd pay for the 10 days.
13. Nearline, because by default Autoclass stops there. When someone opens it, it goes back to Standard.
14. The bucket uses fine-grained access, and the file has an ACL that lets that person in. Either system is enough. Uniform access would prevent this. (They could also have a signed URL, or a role on the whole project.)
15. A signed URL that expires soon.
16. Yes. Public access prevention blocks `allUsers` and `allAuthenticatedUsers`, not signed URLs.

</details>

## Next

EP-09: Cloud Storage, Part 2: encryption, object versioning and retention policies.

---

<sub>Useful links: [Cloud Storage overview](https://docs.cloud.google.com/storage/docs/introduction) · [Buckets](https://docs.cloud.google.com/storage/docs/buckets) · [Objects](https://docs.cloud.google.com/storage/docs/objects) · [Bucket locations](https://docs.cloud.google.com/storage/docs/locations) · [Availability and durability](https://docs.cloud.google.com/storage/docs/availability-durability) · [Storage classes](https://docs.cloud.google.com/storage/docs/storage-classes) · [Pricing](https://cloud.google.com/storage/pricing) · [Soft delete](https://docs.cloud.google.com/storage/docs/soft-delete) · [Object Lifecycle Management](https://docs.cloud.google.com/storage/docs/lifecycle) · [Autoclass](https://docs.cloud.google.com/storage/docs/autoclass) · [Access control](https://docs.cloud.google.com/storage/docs/access-control) · [Public access prevention](https://docs.cloud.google.com/storage/docs/public-access-prevention) · [Uniform bucket-level access](https://docs.cloud.google.com/storage/docs/uniform-bucket-level-access) · [IAM roles for Cloud Storage](https://docs.cloud.google.com/storage/docs/access-control/iam-roles) · [Signed URLs](https://docs.cloud.google.com/storage/docs/access-control/signed-urls) · [Signed policy documents](https://docs.cloud.google.com/storage/docs/authentication/signatures#policy-document)</sub>
