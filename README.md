# 🚀 Dynamics 365 Finance & Operations ISV License Generator

### .NET 7 · Azure Key Vault HSM · USB eToken · Cryptographic Licensing · Enterprise Security

---

## 📌 Overview

The **ISV License Generator** is a secure tool designed to generate **Independent Software Vendor (ISV) license files for Dynamics 365 Finance & Operations** using Hardware Security Modules (HSM), including USB cryptographic tokens and Azure Key Vault.

This tool enables secure license generation when certificates are stored in hardware devices where private keys cannot be exported, ensuring compliance with enterprise-grade cryptographic standards.

---

## 🎯 Purpose

Standard Dynamics 365 license generation tools support only software-based certificates (PFX format). This project enables license generation using:

* USB cryptographic tokens (CSP eToken)
* Azure Key Vault Hardware Security Module (HSM)
* Secure SHA256 cryptographic signing

This ensures compliance with modern enterprise security and cryptography requirements.

---

## ✨ Key Features

* 🔐 Generate ISV licenses for Dynamics 365 Finance & Operations
* 🔑 Support for USB cryptographic tokens (CSP eToken)
* ☁️ Azure Key Vault HSM integration
* 🛡️ Secure SHA256 license signing
* ⚙️ Built using modern .NET 7 framework
* 🧩 Compatible with enterprise licensing workflows
* 🔒 Secure private key protection using HSM

---

## 🏗️ Architecture Overview

| Component              | Description                          |
| ---------------------- | ------------------------------------ |
| License Generator Tool | Core license generation engine       |
| USB eToken             | Hardware-based certificate storage   |
| Azure Key Vault HSM    | Cloud-based hardware security module |
| Dynamics 365 F&O       | Target ERP platform                  |
| Cryptographic Engine   | SHA256 license signing               |

---

## 🛠️ Technology Stack

* .NET 7
* C#
* Azure Key Vault
* Hardware Security Module (HSM)
* Dynamics 365 Finance & Operations
* Cryptographic APIs
* Microsoft AXUtilLib Assembly

---

## 🔐 Cryptographic Security

This tool uses:

* SHA256 hashing algorithm
* Hardware-based private key protection
* Secure digital signing
* Industry-standard encryption protocols

SHA1 support has been removed to ensure compliance with modern security standards.

---

## ☁️ Azure Key Vault HSM Integration

The tool supports Azure Key Vault Premium Tier for secure license signing.

### Requirements

* Azure Key Vault (Premium tier)
* Azure Entra ID App Registration
* Service Principal with Key Vault access
* Certificate stored in Key Vault

### Required Configuration

| Parameter     | Description                     |
| ------------- | ------------------------------- |
| Key Vault DNS | Azure Key Vault endpoint        |
| Key Name      | Certificate stored in Key Vault |
| Tenant ID     | Azure Entra ID Tenant ID        |
| Client ID     | App registration Client ID      |
| Client Secret | App authentication secret       |

---

## 🔑 USB Token Support

Supports license generation using:

* USB cryptographic tokens
* Hardware-stored certificates
* Non-exportable private keys

### Required Inputs

* License output path
* License code
* Customer tenant name
* Customer tenant ID (Serial number)

---

## 🚀 How to Run

### Step 1: Clone Repository

```bash
git clone https://github.com/yourusername/isv-license-generator.git
```

---

### Step 2: Build Project

```bash
dotnet build
```

---

### Step 3: Run Application

```bash
dotnet run
```

---

### Step 4: Generate License

Provide required parameters:

* License Code
* Customer Tenant
* Serial Number
* Key Vault or USB Token configuration

---

## 📂 Project Structure

```
ISVLicenseGenerator/
├── src/
│   ├── LicenseGenerator.cs
│   ├── CryptoService.cs
│   ├── AzureKeyVaultService.cs
│   └── TokenService.cs
├── build/
├── docs/
├── README.md
```

---

## 💼 Enterprise Use Cases

This project supports:

* Dynamics 365 ISV license generation
* Secure ERP licensing workflows
* Enterprise cryptographic signing
* Hardware-based key management
* Cloud-based security integrations

---

## 🔍 Compliance and Security Benefits

* Protects private keys using HSM
* Prevents certificate key export
* Supports enterprise cryptographic policies
* Ensures secure license distribution

---

## ⚠️ Legacy Support Notice

This tool is maintained primarily for legacy support scenarios.

For modern licensing approaches, refer to official Dynamics 365 licensing documentation.

---

## 📈 Business Value

* Enables secure license generation
* Supports enterprise security compliance
* Protects intellectual property
* Enables secure software distribution

---

## 📄 License

This project is provided for educational and enterprise development purposes. Refer to LICENSE file for details.

---

## 🤝 Contributing

Contributions are welcome.

Steps:

1. Fork repository
2. Create feature branch
3. Commit changes
4. Submit pull request
