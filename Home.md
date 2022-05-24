# Day 2 Homework

Create a new directory here: `/pickett_shared/teaching/EPP531_May2022/analyses`.

```
mkdir dbellis-hw
```

I copied the Solenopsis data I was assigned into this directory using a symbolic link.

```
ln -s /pickett_shared/teaching/EPP531_May2022/raw_data/Solenopsis_invicta/SRR6922306_1.fastq
```

I created a results directory here: `/pickett_shared/teaching/EPP531_May2022/analyses/dbellis-hw`

```
mkdir results
```

Before running fastqc, I loaded fastqc using spack.

```
spack load fastqc
```


I ran fastqc on the read set.

```
fastqc -t 6 -o results SRR6922306_1.fastq
```

I copied the html and zip files from my `results` directory into `/pickett_shared/teaching/EPP531_May2022/raw_data/Solenopsis_invicta/fastqc`

```
cp SRR6922306_1_fastqc.html  SRR6922306_1_fastqc.zip /pickett_shared/teaching/EPP531_May2022/raw_data/Solenopsis_invicta/fastqc
```



