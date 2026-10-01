Welcome to the EPP622 Test2!

## EPP622 Test 2

Your Name: Alexandra Duckworth

Server: /lustre/isaac24/proj/UTK0505/aduckwo4/622_test2

Repository URL: -

## Setup

Create directory and symbolically link provided files.

```bash
cd /lustre/isaac24/proj/UTK0505/aduckwo4
mkdir 622_test2
nano link_data.sh
```
Made link_data.sh
```bash
for file in /lustre/isaac24/proj/UTK0505/test2/ref
do
  	echo $file
    ln -s $file .
done
```

```bash
nano link_reads.sh
```

Made link_reads.sh
```bash
for file in /lustre/isaac24/proj/UTK0505/test2/reads
do
	echo $file
	ln -s $file .
done
```
```bash
nano link_check.sh
```

Made link_check.sh
```bash
for file in /lustre/isaac24/proj/UTK0505/test2/check
do
  echo $file
  ln -s $file .
done
```

Ran all three 
```bash
bash link_data.sh
bash link_reads.sh
bash link_check.sh
```