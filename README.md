
[README.md](https://github.com/user-attachments/files/22569444/README.md)
<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Host a Website on Amazon S3

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-host-a-website-on-s3)

**Author:** Nima Weatherly  
**Email:** nima.weatherly@gmail.com

---

![Image](http://learn.nextwork.org/restful_lavender_witty_shark/uploads/aws-host-a-website-on-s3_5d4474f9)

---

## Introducing Today's Project!

In this project, I am setting up an S3 bucket to house resources that will be viewable as a static website. I am doing this project to gain more experience in creating a static site using AWS resources.

### Tools and concepts

Services I used were Amazon S3 . Key concepts I learnt include ACL and Permissions.

### Project reflection

This project took me approximately 20 minutes to complete. The most challenging part was remembering to allow public access for the objects.  It was most rewarding to see things come together in the end after a moment or two of surprise when the site gave me an error on launch. 

---

## How I Set Up an S3 Bucket

Creating an S3 bucket took me took less than 2 minutes.

The Region I picked for my S3 bucket was N. Virginia. The reason this region was chosen is because it is closest to me. Chosing a region closest to where it will be viewed reduces latency.

S3 bucket names are globally unique! This means that there can be only one bucket with a particular name in the world.

![Image](http://learn.nextwork.org/restful_lavender_witty_shark/uploads/aws-host-a-website-on-s3_ba6d42ad)

---

## Upload Website Files to S3

### index.html and image assets

I uploaded two files to my S3 bucket - they were the unzipped version of NextWork-Everyone should be in a job they love file that houses all the images and an HTML file. The HTML file serves as the structure of the webpage. The other file holds all the images that will be used on the webpage.

Both files are necessary for this project as the HTML is only responsible for the structure of the site and requires the other folder that holds the assets (pictures) to access the images that are displayed.

![Image](http://learn.nextwork.org/restful_lavender_witty_shark/uploads/aws-host-a-website-on-s3_a265af88)

---

## Static Website Hosting on S3

Website hosting is a service that provides storage space on a server for a website's files, making them accessible to users on the internet..

To enable website hosting with my S3 bucket, I configured static website hosting and gave it index.html as the main page of my site.

An Access Control List provides a way to grant or deny permissions for Amazon S3 buckets and objects, and also to control network traffic at the subnet level in Amazon Virtual Private Clouds. Amazon recommends disabling ACLs but for this project it was enabled to get hands on knowledge of handling ACLs.

![Image](http://learn.nextwork.org/restful_lavender_witty_shark/uploads/aws-host-a-website-on-s3_c22c54c0)

---

## Bucket Endpoints

Once static website is enabled, S3 produces a bucket endpoint URL, which is a unique address that allows users to access an Amazon S3 bucket as a static website.

When I first visited the bucket endpoint URL, I saw a 403 forbidden error. The reason for this error was the objects in the project were not yet public. The default state is private so you must manually go in and change the permissions on them to allow visitors to the site to access them.

![Image](http://learn.nextwork.org/restful_lavender_witty_shark/uploads/aws-host-a-website-on-s3_22ce4daf)

---

## Success!

To resolve this 403 Forbidden error, I made the objects in the S3 public

![Image](http://learn.nextwork.org/restful_lavender_witty_shark/uploads/aws-host-a-website-on-s3_5d4474f9)

---

## Bucket Policies

An alternative to ACLs are bucket policies, which  is a JSON-based access policy that defines permissions for an Amazon S3 bucket, controlling who can access the bucket and what actions they can perform. The benefit of using bucket policies is that only the bucket owner can associate a policy with a bucket, and the permissions apply to all objects owned by the bucket owner.... while ACLs are useful to define which AWS accounts or predefined groups are granted access and specify the type of access (e.g., read, write). ACLs operate at the resource level and are attached as subresources to buckets or objects.

My bucket policy prevents index.html from being deleted. I tested this by attempting to delete the file and saw "Failed to delete objects."

![Image](http://learn.nextwork.org/restful_lavender_witty_shark/uploads/aws-host-a-website-on-s3_sm2sm2sm)

---

---
