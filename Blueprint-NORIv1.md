# 📘 Blueprint-NORIv1

This is a step-by-step tutorial with instructions on how to run tests using the **Blueprint-ns3-nori-v1**, designed for researchers and developers working with **Open RAN simulations**.

> **Note:** All necessary dependencies are already included in this blueprint, including **ns-3**, the **NR 5G LENA module**, and the **NORI module**.

---

## 📦 Preparing the Environment

Access the main `ns-3` directory:

```bash
cd ~/ns-3-dev/
```

Configure and build `ns-3` with:

```bash
bash config_build_ns3.sh
```

If everything is correct, the build should complete successfully.
If you encounter errors, try cleaning the build and configuring it again:

```bash
./ns3 clean
bash config_build_ns3.sh
```

---

## ▶️ Running NORI Examples

### Basic Example (`nori-sample`)

This example simulates a **gNB** and a **UE** exchanging UDP packets:

```bash
bash run_nori_sample.sh
```

### MIMO Scenario (`nori-mimo`)

To run a scenario with **MIMO** support:

```bash
bash run_nori_mimo_demo.sh
```

### Setup Verification

* A `SETUP-RESPONSE-SUCCESS` message indicates that the setup was completed successfully, and the gNB is now ready to receive subscriptions.
* If you receive `SETUP-RESPONSE-FAILURE`, redeploy the RIC and uninstall the current xApp:

```bash
cd ~/xapp-nori
bash redeploy_ric.sh
dms_cli uninstall xappnori ricxapp
```

Then, try running the example again.

---

## ⚙️ Running the xApp

Open a **second terminal** to work with the xApp. Navigate to the xApp directory:

```bash
cd ~/xapp-nori
```

To perform the subscription, run:

```bash
bash resubscribe.sh
```

In the **ns-3 terminal**, you'll see **RIC Indication** encoded messages being sent.

> The first RIC Indication message is sent as soon as the subscription is made. In some cases, the following messages may take 10 seconds to 1 minute to appear.

---

Let me know if you want this formatted for GitHub Wiki (e.g., with internal links or collapsible sections) or if you're ready for the `Blueprint-NORIv2` version.