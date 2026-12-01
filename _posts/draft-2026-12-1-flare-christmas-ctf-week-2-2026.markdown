---
layout: post
title: Flare Christmas CTF Week 2 2026
date: 2026-12-1 22:00:00 +0000
---

It's officially week 2 of Flare's 'Home Alone' themed CTF and I want that t-shirt so let's get cracking! This was a first for me as it involved setting up Docker containers, which I don't have any experience with. The Docker image is a metaphor for Kevin's house being built over a series of steps and the leftover information which allows us to reconstruct the flags. This week was decidedly more challenging than week 1, which I really enjoyed as it pushed me to learn about some new concepts.

## Starting Point (50 points)
The first challenge includes a download for a zip archive containing a Docker image, so our first step is to set up the Docker container and inspect the file system.
`docker create --name flare-ctf flare_layer_challenge:latest`

Export the filesystem to a tar archive
`docker export flare-ctf -o filesystem.tar`

There is a json file called `d8de38c8a9cd26e2d19aca25027c96720d9dde7a4a96f40dc9f59286d86577cf.json` which lists out all of the steps the docker container takes upon being run. I opened this in an online pretty-print tool ('jsonlint[.]com/json-pretty-print') to more easily parse it. I searched for 'flag' and found the following command: 

`/bin/sh -c echo -n \"$(curl -s https://dpaste[.]org/zkeHM/raw)\" | openssl enc -aes-256-cbc -pbkdf2 -pass file:/vault/key.txt -out /vault/flag.enc`

This shows that the flag was fetched from dpaste[.]org using curl and then encrypted using openssl with a key stored in `/vault/key.txt` and written to `/vault/flag.enc`. This can be decrypted by adding the `-d` flag, changing `-out` for `-in` and specifying the desired path of the output file. I opened my WSL Ubuntu install and ran this command from the vault directory, revealing the flag:

`openssl enc -d -aes-256-cbc -pbkdf2 -pass key.txt -in flag.enc -out flag.txt`

## False Floor (50 points)
We are hinted that a flag was hidden somewhere obvious during the build and then deleted. I inspected the list of Docker container steps and searched for `rm ` (the command for removing files). This showed the following command being run:

`/bin/sh -c rm /secrets/flag.txt`

This indicates that we are looking for a file at `/secrets/flag.txt` which will be removed when the Docker container runs. However, the file system I extracted is from *after* all the commands have run, so the flag will have been deleted. We need to look at the state of the Docker image before `docker create` has been run. Going back to the original zip archive download I could see it was full of tar archives, some of which were quite large. This is where we will find much of the information for the further challenges. In one of these archives, I found the `secrets` directory, with flag.txt inside.

## Fine Print (100 points)
Having been prompted to investigate the magazine information, found in one of the tar archives within the original zip archive download, I found two files: `magazine.png` and `magazine.txt`. The text file gave a hint about LSB bit planes and contained a suspiciously large amount of whitespace. We'll come back to both later. 

By running `strings -n 10 magazine.png` I was able to locate the flag which was contained as a comment in the header of the file. You would also be able to find this by opening the file in a hex editor (such as hexed[.]it) or an image metadata viewer (such as metadataview[.]com).

## Rough Draft (100 points)
This challenge is connected to a folder containing `pet_flap.svg` and `pet_flap.txt`. Upon inspecting the text file, I found a hint suggesting to check hidden layers. Opening the svg file in a browser and right-clicking to inspect image shows the layers of the image, revealing two layers that are tagged with `style="display:none"`, hiding them. The one labelled 'Draft' is a QR code which I scanned to reveal the flag for this challenge. The other, labelled 'Behind the flap' is relevant to the next challenge.

## The Full Picture (200 points)
This challenge is quite a bit larger and split into three stages. Interestingly, I found it more challenging than the final challenge. I enjoyed the multi-step process and the links to previous challenges.

### LSB bit planes
Following the hint received in the 'Fine Print' challenge, I uploaded `magazine.png` to an online steganography tool (scanly[.]co/bit-plane). 'LSB bit planes' refers to the process of concealing data in an image by modifying the least significant bits of colour data in an image. This does not visually alter the image and can be used for data concealment or exfiltration. Looking at the least significant bit only of the blue channel revealed the first fragment of a QR code that needs assembling to complete this challenge.

### Hidden layers
I obtained the second portion of the QR code from the same `pet_flap.svg` file used in the 'Rough Draft' challenge. This is the hidden layer labelled 'Behind the flap' that I called out earlier.

### Embedded files
There is another large archive from which we have used no files so far. This contains, again, two files: `feathers.jpg` and `feathers.txt`. The text file contains a familiar-looking hint suggesting we look at embedded files. Running `strings -n 10 feathers.jpg` revealed `paint-can.tar` hidden within the image, suggesting to me that there was an archive concealed within the image. By uploading the file to an online binwalk utility (a tool used for extracting files and code from arbitrary binary) I was able to identify that after the jpg, at offset 85145, there was gzip compressed data, matching the name I found with strings (`paint-can.tar`). I downloaded and extracted the archive, revealing an archive named `tarantula.zip` within. Extracting this revealed the final portion of the QR code, `polaroid.png`.

After trying and failing to jankily assemble the QR code portions in MS Paint, I uploaded them to Google Gemini and it was able to quickly combine them for me to scan, retrieving the flag. Nice!

## Silent Reading (300 points)
We are hinted to once again explore Kevin's magazine article. This brings us back to the suspicious whitespace contained in `magazine.txt`, which is a mixture of tabs and spaces. Every other line contains just a tab character, while the rest are a mix of tabs and spaces. This is ASCII text encoded as binary which will decode to give the flag. I used an online decoder (tio[.]run/#whitespace) to convert the whitespace, recovering the flag.
