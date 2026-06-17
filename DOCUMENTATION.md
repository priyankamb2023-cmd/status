<div align="center">
  <h1>🧬 GenXFlow</h1>
  <p><strong>A Full-Stack Bioinformatics Pipeline Execution Engine</strong></p>
  <p>
    <img src="https://img.shields.io/badge/Python-3.10-blue.svg" alt="Python Version">
    <img src="https://img.shields.io/badge/FastAPI-0.109-009688.svg" alt="FastAPI">
    <img src="https://img.shields.io/badge/React-18-61DAFB.svg" alt="React">
    <img src="https://img.shields.io/badge/Database-MySQL-orange.svg" alt="MySQL">
    <img src="https://img.shields.io/badge/Environment-Conda-green.svg" alt="Conda">
  </p>
</div>

---

## 📖 Table of Contents
1. [About The Project](#-about-the-project)
2. [Key Features](#-key-features)
3. [System Architecture](#-system-architecture)
4. [Bioinformatics Workflows](#-bioinformatics-workflows)
5. [Installation & Setup](#-installation--setup)
6. [Running Locally](#-running-locally)
7. [Cloud Deployment](#-cloud-deployment)
8. [Project Structure](#-project-structure)
9. [Troubleshooting & FAQs](#-troubleshooting--faqs)

---

## 💡 About The Project

**GenXFlow** is an advanced, robust, and highly scalable pipeline execution platform designed to simplify the processing of heavy genomic data. Built for researchers and institutions, it eliminates the need for complex command-line interactions by providing a modern web interface that orchestrates underlying bioinformatics binaries asynchronously.

Whether you are performing **16S Microbiome Taxonomy Classification** or **Long-Read Nanopore Genome Assembly**, GenXFlow abstracts the environment configuration, job scheduling, and result visualization.

---

## ✨ Key Features

1. **Automated Bioinformatics Engine**: Dynamically generates and executes complex bash scripts for heavy genomic workloads directly from UI inputs.
2. **Asynchronous Task Queue**: Features a custom built-in scheduler (Server & Worker paradigm) that manages long-running analyses in the background, ensuring the web API remains lightning fast.
3. **Interactive React Dashboard**: A modern, real-time client interface where users can upload FASTQ/QZA files, configure pipeline parameters, and monitor live progress/logs.
4. **Institutional Security & RBAC**: Secure MySQL-backed user management with hashed passwords (bcrypt), JWT sessions, Super Admin controls, and an automated financial ledger system for tracking "computational credits."
5. **Cross-Platform Provisioning**: End-to-end automated environment setup via bash installers (`install.sh` / `setup_ubuntu.sh`) that handle Mamba, Conda environments, Python dependencies, and database schemas automatically.

---

## 🏗️ System Architecture

GenXFlow operates on a highly decoupled architecture separating the client interface, the API server, and the intensive job execution workers.

```mermaid
graph TD
    Client[React/Vite Frontend] -->|REST API Requests| API[FastAPI Server]
    
    subgraph Backend Infrastructure
    API <-->|Read/Write| DB[(MySQL Database)]
    API -->|Submit Pipeline| Queue[Job Queue System]
    end
    
    subgraph Asynchronous Workers
    Queue --> Worker[Python Schedulers]
    Worker -->|Execute| Bash[Bash Pipeline Scripts]
    Bash --> Bio1[QIIME 2 Core]
    Bash --> Bio2[Flye / Spades]
    Bash --> Bio3[Minimap2 / Prokka]
    end
    
    Bash -.->|Streams Logs| DB
    Worker -.->|Updates Status| DB
```

---

## 🧬 Bioinformatics Workflows

GenXFlow currently supports two major biological workflows, fully packaged via Conda dependencies:

### 1. Microbiome Analysis (16S rRNA)
Powered by **QIIME 2**, this pipeline automatically handles:
- **Data Import**: Ingestion of FASTQ Paired/Single End reads.
- **Quality Control**: Demultiplexing and sequence visualization.
- **Denoising (DADA2)**: Chimeric sequence removal and feature table generation.
- **Phylogeny & Diversity**: Core metrics calculation (Alpha/Beta diversity, Emperor plots).
- **Taxonomy Classification**: Machine learning classification via pre-trained SILVA datasets using `scikit-learn`.

### 2. Nanopore Assembly & Mapping
Designed for long-read data (Oxford Nanopore Technologies), this workflow executes:
- **Trimming & Filtering**: `Porechop` and `Filtlong` for adapter removal.
- **De Novo Assembly**: Choice of `Flye` or `SPAdes`.
- **Read Mapping**: `Minimap2` for aligning reads to the assembled contigs.
- **Polishing & Annotation**: `Racon` for error correction and `Prokka` for rapid prokaryotic genome annotation.
- **Metrics Check**: `FastQC` and `QUAST`.

---

## 🛠️ Installation & Setup

GenXFlow is built to run natively on **Linux** (or Windows via **WSL2**).

### Prerequisites
- Ubuntu 20.04/22.04 or WSL2 on Windows.
- MySQL Server installed locally (`sudo apt install mysql-server`).
- Node.js (v18+) and npm.

### 1. Automated Environment Setup
Clone the repository and run the auto-installer. This script will detect your environment, install Mamba, create the Conda `pipeline` environment, and install all heavy binaries.

```bash
cd genxflowv21
chmod +x install.sh
./install.sh
```

### 2. Database Initialization
Start your MySQL service and initialize the schemas. You will be interactively prompted to create your Super Admin user.

```bash
sudo service mysql start
conda activate pipeline
python create_user.py
```

---

## 🚀 Running Locally

To run the application locally, open **three separate terminal windows**:

### Terminal 1: FastAPI Backend
Hosts the core API on port 5000.
```bash
cd genxflowv21/app
conda activate pipeline
./start.sh
```

### Terminal 2: Job Schedulers
Starts the background queue server and worker.
```bash
cd genxflowv21/app
conda activate pipeline
python start_schedulers.py
```

### Terminal 3: React Frontend
Serves the web UI.
```bash
cd genxflowv21/frontend
npm install   # (Only needed on first run)
npm run dev
```

Open your browser to `http://localhost:5173` and log in using your newly created Super Admin credentials!

---

## ☁️ Cloud Deployment

For production deployments processing large genomic datasets, the following architecture is recommended:

| Requirement | Minimum (Small Genomes) | Recommended (Large Genomes) |
| :--- | :--- | :--- |
| **CPU** | 4 vCPUs | 16+ vCPUs |
| **Memory (RAM)** | 16 GB - 32 GB | 128 GB - 256 GB+ |
| **Storage (SSD)** | 100 GB NVMe | 500 GB+ NVMe |

**Deployment Steps:**
1. Provision a high-memory Ubuntu instance (e.g., AWS `r6i.4xlarge`).
2. Run the full system provisioner: `chmod +x setup_ubuntu.sh && ./setup_ubuntu.sh`
3. Launch services using `nohup` or `systemd` wrappers.

---

## 📂 Project Structure

```text
genxflowv21/
├── app/                        # Main FastAPI Backend Application
│   ├── controllers/            # Route logic and HTTP responses
│   ├── handlers/               # Background task managers
│   ├── models/                 # Database schemas and Bash Script Generators
│   │   ├── qiime2_pipeline.py  # Script generator for Microbiome workflows
│   │   └── newpipeline.py      # Script generator for Assembly workflows
│   ├── routers/                # API endpoint definitions
│   ├── utils/                  # Cryptography, auth, and IO utilities
│   ├── schedular.py            # Async Worker daemon
│   ├── start_schedulers.py     # Worker/Server queue entry point
│   ├── start.sh                # Uvicorn boot script
│   └── main.py                 # FastAPI application root
├── frontend/                   # React web application
│   ├── src/                    # UI Components, Layouts, and Views
│   ├── vite.config.js          # Proxy configurations (Port 5000)
│   └── package.json            # Node.js dependencies
├── qiime2_resources/           # Local storage for pre-trained SILVA classifiers
├── create_user.py              # CLI tool for DB user provisioning
├── install.sh                  # Miniconda environment auto-installer
├── setup_ubuntu.sh             # Full-system cloud instance provisioner
├── environment.yml             # Conda bioinformatics dependencies
└── requirements.txt            # Python/Pip dependencies list
```

---

## ⚠️ Troubleshooting & FAQs

### 1. Cannot log in on the frontend (Network Error)
Ensure that your `frontend/vite.config.js` is proxying to `http://localhost:5000` (or your backend's active port) rather than a hardcoded private network IP. If you changed the proxy, restart `npm run dev`.

### 2. QIIME 2 Classifier `scikit-learn` Version Mismatch
If the Taxonomy step fails with a data-corruption error regarding `scikit-learn`, your local `.qza` classifier was trained on an older library. The system is designed to auto-download the correct `2024.10` classifier. Delete your old `silva-138-99-nb-classifier.qza` from `qiime2_resources/` and re-run the pipeline to trigger the auto-download.

### 3. "Permission Denied" when running Vite or Pipeline scripts
If you encounter permission errors on Linux/WSL, it means scripts lack execution flags or your `node_modules` were built in Windows.
- **For scripts**: Run `chmod +x app/start.sh install.sh setup_ubuntu.sh`
- **For Frontend**: Run `rm -rf frontend/node_modules` and then run `npm install` directly inside your Linux/WSL terminal to fetch the native binaries.

### 4. Background jobs are stuck in "Pending"
Ensure that Terminal 2 (`python start_schedulers.py`) is running and has successfully connected to the MySQL database. You should see `Worker poll status` outputs in the console.
