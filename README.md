# Edge Impulse Demo Installation Guide

This guide explains how to install and run the Edge Impulse Linux client on a Qualcomm device (e.g., RB3 Gen2, QCS6490) and connect it to Edge Impulse Studio.

---

## 📘 Context

Edge Impulse provides an end-to-end platform for developing, training, and deploying AI models on edge devices.  
This setup enables:

- Device registration
- Real-time inference on the device

---

## 🔹 1️⃣ Create an Edge Impulse Account

Sign up here:  
👉 https://studio.edgeimpulse.com/signup

---

## 🔹 2️⃣ Connect to the Device via SSH

Use your host computer to SSH into the device:

```bash
ssh aim@<device_ip_address>
```
Default password: aim123

---

## 🔹 3️⃣ Install Edge Impulse CLI on the Device

Run the installer:
```bash
wget https://cdn.edgeimpulse.com/firmware/linux/setup-edge-impulse-qc-linux.sh
sh setup-edge-impulse-qc-linux.sh
```

---

## 🔹 4️⃣ Connect the Device to Edge Impulse Studio

Start the Edge Impulse Linux client:
```bash
edge-impulse-linux
```

Verify the device connection here:
👉 https://studio.edgeimpulse.com/studio/profile/projects

Your device should appear in the "**Device**" tab.

---

## 🔹 5️⃣ Run the Application

Run the application:
```bash
edge-impulse-linux-runner
```

---

## 📌 Reference

Qualcomm RB3 Gen 2 documentation:
👉 https://docs.edgeimpulse.com/hardware/boards/qualcomm-rb3-gen-2-dev-kit#next-steps-building-a-machine-learning-model
