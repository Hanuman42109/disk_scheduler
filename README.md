# Disk Scheduling and Access Time

This repository contains the work and analysis for **Disk Scheduling and Disk Access Time** using the **OSTEP `disk.py` simulator**.

The goal of this repo is to understand how hard disks handle access requests and how different factors such as **seek time**, **rotation time**, **transfer time**, and **scheduling policies** affect overall disk performance.

---

## 📌 Objectives

- Understand the components of disk access time:
  - Seek Time
  - Rotation Time
  - Transfer Time
- Analyze the impact of:
  - Different disk request patterns
  - Seek rates
  - Rotation rates
- Compare disk scheduling policies:
  - FIFO (First In, First Out)
  - SSTF (Shortest Seek-Time First)
  - SATF (Shortest Access-Time First)

---

## 🛠️ Simulator Used

- **OSTEP Disk Simulator**: `disk.py`  
- Reference: *Operating Systems: Three Easy Pieces* by Remzi H. Arpaci-Dusseau and Andrea C. Arpaci-Dusseau

No modifications were made to the simulator code. All experiments were conducted by varying command-line parameters.

---

## ▶️ How to Run the Experiments

Make sure Python 3 is installed.

### Basic Disk Access Time
```bash
python3 disk.py -a 0
python3 disk.py -a 6
python3 disk.py -a 30
python3 disk.py -a 7,30,8
python3 disk.py -a 10,11,12,13
```

### Impact of Seek Rate
```bash
python3 disk.py -a 7,30,8 -S 2
python3 disk.py -a 7,30,8 -S 8
python3 disk.py -a 7,30,8 -S 40
python3 disk.py -a 7,30,8 -S 0.1
```

### Impact of Rotation Rate
```bash
python3 disk.py -a 7,30,8 -R 0.1
python3 disk.py -a 7,30,8 -R 0.5
python3 disk.py -a 7,30,8 -R 0.01
```

### Disk Scheduling Policies
```bash
python3 disk.py -a 7,30,8 -p FIFO
python3 disk.py -a 7,30,8 -p SSTF
python3 disk.py -a 7,30,8 -p SATF
```

---

## 📚 References

- Arpaci-Dusseau, R. H., & Arpaci-Dusseau, A. C. (2023). *Operating Systems: Three Easy Pieces*.  
  https://pages.cs.wisc.edu/~remzi/OSTEP/
- OSTEP Disk Scheduling Simulator (`disk.py`)

---

## ✅ Notes

- No additional code was written for this repo.
- All results were obtained using the provided simulator.
- Focus of the repo is **analysis and understanding**, not implementation.