# Dimension Reversion
Have you played Minecraft 20w14∞ The Ultimate Content update?

If yes, then you have definitely found a great dimension. But what if you don't remember the ***keyword*** you wrote in the book?

Here Dimension Reversion comes into play (yes I know it's very niche). You press F3 and get the debug menu.

<img width="1917" height="1078" alt="Screenshot 2026-12-31 182131" src="https://github.com/user-attachments/assets/846219a2-9f0e-4a7c-9dee-3a6dc2c09510" />


Do you see the \_generated:*number* tag? The number is called the ***id*** . Once you run the program, you will input the ***id*** for it to find the ***keyword*** you need.

You go back to Minecraft and you type one of the ***keywords*** the program gives you into the book. Sure enough, here is your beautiful dimension with the id you wanted!

### Boasting about speed

It normally takes ~5 minutes on a Google Colab free T4 GPU runtime, with the first ID showing at around 30 seconds!

### Requirements

Nvidia GPU with CUDA and at least 3GB VRAM (on some tests with T4 on Google Colab, it used <2 GB VRAM so 3GB for good measure)

Probably any normal amount of RAM is ok, even 4 gigs is probably enough (if you have 8 or more, definitely)

CuPy on Python (requirements for that in https://docs.cupy.dev/en/stable/install.html)

### Installation

Download it, git clone it, i don't care as long as it gets all into a folder. Go to your terminal, cd to that folder and run:

nvcc -cubin -arch=native sha256.cu -o sha256.cubin

A sha256.cubin should pop up. Now you are ready to just run the script (preferably on the terminal so it can access the cubin although I'm stupid)

### AI notice

Claude acted as a bug finder, chose the paths I took (modifying mochimodev/cuda-hashing-algos was its idea) and called well documented functions I could not understand (I don't understand the grids and device/GPU stuff. Remember! *Me stupid* (and inexperienced with any library))

