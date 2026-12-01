### 📑 Guide to Software Registration at INPI (Brazil)

This guide describes, step by step, how to register a computer program with Brazil's National Institute of Industrial Property (**INPI**).
It is a reference map for researchers to generate the hash, prepare the documentation, and navigate the federal portals.
The procedure is based on INPI's official **[Software Registration Manual](https://www.gov.br/inpi/pt-br/servicos/programas-de-computador/programa-de-computador-manual-completo)** (in Portuguese).

| Item | Summary |
| :--- | :--- |
| **Fee** | R$ 210.00 (service code 730). INPI offers no discount for software services. |
| **Estimated time** | Up to 8 calendar days for the certificate, according to the official service page. |
| **Official service page** | [Solicitar o registro de programa de computador](https://www.gov.br/pt-br/servicos/solicitar-o-registro-de-programa-de-computador) |

*Fees and deadlines change; always confirm them on the official INPI pages before paying.*

---

### Prerequisites and Required Portals

Before starting, make sure you have active accounts on the following federal platforms:

* **[Gov.br account](https://sso.acesso.gov.br/)**: individual or company account at the **Silver (Prata)** or **Gold (Ouro)** level, required for the digital signature.
* **[e-INPI portal](https://busca.inpi.gov.br/pePI/)**: INPI's main system for issuing payment slips, filing petitions, and tracking the registration status.

---

### Step 1: Generate the Cryptographic Hash (Digital Summary)

INPI does not store the readable source code of the software being registered.
To protect the source code, you submit a **hash value (preferably SHA-256)** of it instead.
Compress the whole source code directory into a single file (e.g., `source_code.zip` or `source_code.tar.gz`), open your operating system's terminal, and run the matching command to obtain the 64-character key:

```bash
# Linux / macOS
shasum -a 256 source_code.zip

# Windows (PowerShell)
Get-FileHash source_code.zip -Algorithm SHA256
```

**Copy the generated value** and **store it**, together with the exact compressed file, in a safe place.
You will paste this value into the electronic form in Step 3, and the archived file is your proof if the registration is ever challenged.

---

### Step 2: Issue and Pay the GRU (Federal Payment Slip)

Every software registration has a mandatory federal fee, paid before the application is filed, through a **Guia de Recolhimento da União (GRU)**:

1. Go to **[INPI's GRU issuing system](https://meu.inpi.gov.br/pag/)**.
2. Log in with your e-INPI / Gov.br credentials.
3. Under **Tipo de Serviço** (service type), choose *Registro de Programas de Computador*.
4. Under **Serviço** (service), choose *Pedido de registro de programa de computador* (**service code 730**).
5. **Download the GRU** (*Gerar Boleto*).
6. **Pay the GRU**.
7. Keep the **payment receipt** and the **GRU number**.

---

### Step 3: Fill in the Electronic Form (e-Software)

INPI may take 24 to 48 business hours to process the payment and unlock the form.
Once the GRU payment has cleared, follow these steps:

1. Open the electronic filing system: **[e-Software](https://gru.inpi.gov.br/peticionamentoeletronico/)**.
2. Enter the paid GRU number to start the petition.
3. Provide the requested technical information:
   * **Software title:** the official name of the program.
   * **Programming languages:** the languages used in development.
   * **Creation date:** the date the software became functional.
   * **Field of application:** categorize the software using the classification table provided by INPI.
   * **Digital summary (hash):** paste exactly the **SHA-256** key obtained in *Step 1*.

```
+-----------------------------------------------------------------+
|                        e-Software Portal                        |
+-----------------------------------------------------------------+
|                                                                 |
|  GRU number: [ 2026XXXXXXXXX ] -> [ VALIDATED ]                 |
|                                                                 |
|  Software title: [ Your App Name ]                              |
|  Language: [ Python / TypeScript ]                              |
|                                                                 |
|  Digital summary (SHA-256):                                     |
|  [ a591a6d40bf420404a01173cfb7a1200150931d871e... ]             |
|                                                                 |
+-----------------------------------------------------------------+
```

*Figure 1: Conceptual representation of the data form in the e-Software system.*

---

### Step 4: Sign the Declaration of Truthfulness

The last requirement is to attach the **Declaração de Veracidade** (declaration of truthfulness), digitally signed:

1. The e-Software system generates a PDF summarizing the declared data and the SHA-256 hash value.
2. Download the PDF generated by e-Software.
3. Go to the **[Gov.br Digital Signer](https://assinador.iti.br/assinatura/index.xhtml)**.
4. Upload the PDF and sign it digitally with your Silver or Gold account.
5. Download the signed document (it includes the Gov.br signature manifest at the end).
6. **(Optional)** Validate the signed document with the **[Electronic Signature Validation Service](https://validar.iti.gov.br/)**.
7. Return to e-Software, upload the signed PDF, and click **Protocolar Pedido** (file application).

---

### Step 5: Track the Application and Download the Certificate

After a successful filing, the process is automated. The decision is published in the **[RPI (Revista da Propriedade Industrial)](https://revistas.inpi.gov.br/rpi/)**, issued weekly on Tuesdays.
You can follow the publication by searching for your name, the software name, or the filing number on the **[INPI Search Portal](https://busca.inpi.gov.br/pePI/)**. <br><br>
Once the status reads **"Concedido"** (granted), the **Computer Program Registration Certificate** is available for download as a PDF.
For questions, contact INPI through its **[Contact page](https://faleconosco.inpi.gov.br/faleconosco/)**.

---

### ⚖️ Legal Notice

*This repository is a simplified technical reference guide.
It does not replace the regulatory manuals and up-to-date guidelines published on the official
[INPI portal](https://www.gov.br/inpi/).*
