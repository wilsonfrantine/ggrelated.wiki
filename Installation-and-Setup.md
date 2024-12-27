# ⚙️ Installation and Setup

Welcome to the installation guide for `ggrelated`! Follow the steps below to set up the project and start generating genetic relatedness plots.

---

## 📋 Prerequisites
Before installing `ggrelated`, make sure you have the following requirements:

- **R (version 4.0 or higher)**  
- **RStudio (recommended for ease of use)**  
- **ggplot2** (for plotting)  
- **related** (for genetic relatedness calculations)  
- **Colony** software (for generating input files)  

---

## 📥 Installation
### 1. Clone the Repository or download the file
```bash
git clone https://github.com/wilsonfrantine/ggrelated.git
```

### 2. Open RStudio and Load the Script
```r
source("ggrelated/Related.r")
```

> Remember your path/Related.r must be replaced relative to your working directory

### 3. Install Required Packages
If you don’t have the required packages, install them using:
```r
install.packages(c("ggplot2", "related"))
```

---

## 🧪 Testing the Setup
Run the following command to ensure everything is working correctly:
```r
example_plot()
```
This should generate a sample plot using test data.

If you encounter any errors, check if the required packages are installed and loaded properly.

---

## ✅ Next Steps
- [[Using ggrelated](https://chatgpt.com/c/676f016a-a34c-800c-b435-a5fdb9f1d07f#)](#)
- [[Examples and Visualizations](https://chatgpt.com/c/676f016a-a34c-800c-b435-a5fdb9f1d07f#)](#)
- [[Troubleshooting](https://chatgpt.com/c/676f016a-a34c-800c-b435-a5fdb9f1d07f#)](#)

Happy plotting! 🚀