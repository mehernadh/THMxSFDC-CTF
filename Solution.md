# THMxSFDC Cloud Leak Challenge Writeup

**Challenge Name:** Cloud : "Cloud leak"

**Challenge Description:** At The Hackers Meetup Hyderabad, we follow a theme-based approach for our meetups. This time, we're exploring Emerging Technologies. As part of this theme, we've crafted a challenge focused on the cloud, the global hub for data storage and access.

In this challenge, you'll need to solve two flags to put your cloud expertise to the test.

**File Link:** Cloud Leak

**Flag Format:** `THMxSFDC{…}`

## Prerequisites

Before diving into the challenge, ensure the following tools are installed on your system:

- **AWS CLI** - For interacting with AWS services.
- **ExifTool** - To extract metadata from images.
- **Steghide** - To analyze and extract hidden data from images.

---

## Challenge Walkthrough

### Step 1: Download the JPG File

The first step involves downloading the provided JPG file from the TryHackMe challenge. Save the file onto your local system or virtual machine for further analysis.

<img width="308" height="67" alt="image" src="https://github.com/user-attachments/assets/076dcbe9-df09-4cc1-966a-83ddb5230528" />

### Step 2: Inspect Metadata of the Image

Using ExifTool, extract the metadata of the downloaded image:

```bash
exiftool AWS_S3.jpg
```

Carefully review the metadata output. Within the comments section, you will find an AWS S3 bucket name. Save this bucket name as it will be essential for accessing data stored in the S3 bucket later.

<img width="442" height="78" alt="image" src="https://github.com/user-attachments/assets/e2f00d5c-2875-425a-875e-425531f7b116" />

### Step 3: Search for Hidden Data in the Image

To check for hidden data in the image, use Steghide:

```bash
steghide extract -sf challenge.jpg
```

Since no password is required, the hidden data will be extracted successfully. The extracted file, `data.txt`, contains the AWS Access Key and AWS Secret Access Key.

Save these keys as they are required to configure AWS CLI.

<img width="335" height="79" alt="image" src="https://github.com/user-attachments/assets/b6ad1807-c8e9-4cc5-bc61-f3d41e18617f" />

<img width="564" height="262" alt="image" src="https://github.com/user-attachments/assets/764c8f5e-009e-4bcd-9916-24c6ca2b50bd" />


### Step 4: Configure AWS CLI

Use the extracted keys to configure AWS CLI. Run the following command and enter the keys when prompted:

```bash
aws configure
```

<img width="602" height="94" alt="image" src="https://github.com/user-attachments/assets/f05745dc-9791-4f34-a3dd-2613044db5c1" />

### Step 5: List the S3 Bucket Contents

With AWS CLI configured, access the S3 bucket to view its contents:

```bash
aws s3 ls s3://mybucketname
```

<img width="479" height="87" alt="image" src="https://github.com/user-attachments/assets/43fea350-d129-45c5-aaf2-f705abaf177a" />

### Step 6: Download the Files

Download the files from the S3 bucket to your local system:

```bash
aws s3 cp s3://mybucketname/flag2.txt ./flag2.txt
aws s3 cp s3://mybucketname/gettheflagdecoded.txt ./gettheflagdecoded.txt
```

<img width="602" height="121" alt="image" src="https://github.com/user-attachments/assets/8677c29a-c74d-445e-a1c0-6f14e03de351" />

### Step 7: Analyze the Files

- **Flag2.txt:** Open `flag2.txt`, and you will notice that the content is encoded. This requires further decoding to reveal the actual flag.

- **Gettheflagdecoded.txt:** Open `gettheflagdecoded.txt`. Carefully review the Python code. It contains logic to decode a flag. Here you will find your Flag1.

<img width="356" height="111" alt="image" src="https://github.com/user-attachments/assets/467a3d18-a7d9-46a2-9595-9e0ff90c2cfd" />

### Step 8: Create a python file and replace Flag1 Data with Encoded Flag2

Make a Python file using the code in the `gettheflagdecoded.txt`.Then replace the data used for Flag1 with the encoded content of `flag2.txt`.

<img width="471" height="225" alt="image" src="https://github.com/user-attachments/assets/bfcaf780-aca3-4729-9c74-74b7f86398c4" />

### Step 9: Execute the Modified Script

Run the modified script to decode and extract the second flag:

```bash
python suspicious.py
```

<img width="414" height="75" alt="image" src="https://github.com/user-attachments/assets/596642d8-6db1-41d7-aedb-60e863116e7c" />

---

## Conclusion

Congratulations! You have successfully completed the challenge and retrieved both flags:

**Flag 1:**

```text
THMxSFDC{ Hurray_You_got_Flag1}
```

**Flag 2:**

```text
THMxSFDC{Yay_You_Got_AWS_Bucket_Key}
```

This challenge required a combination of tools and techniques, including metadata analysis, steganography, AWS CLI, and Python scripting.

**Happy Hacking!**
