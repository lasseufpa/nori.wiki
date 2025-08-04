# Blueprint-NS3-NORIv2

In the *README.md* file of the **nori** module, located at `/home/openran-br/ns-3-dev/contrib/nori/README.md`, there is an explanation on how to install all necessary requirements for the module to work correctly. However, if you are using **Blueprint-NORIv2**, all requirements have already been downloaded and installed automatically, including **ns-3**, the **NR 5G LENA module**, and the **NORI module**.

# Running the Blueprint-NS3-NORIv2:

1. Download the `.zip` file. [Nori Nextcloud](https://nextcloud.lasseufpa.org/s/jXaEsqECXiEQfys)
2. Unzip the file. It contains the blueprint's virtual disk in `.vdi` format.
3. Open **VirtualBox**, go to **Tools → Media → Add Disk**, and select the unzipped virtual disk.

Then, start creating a new virtual machine:

![image](https://github.com/user-attachments/assets/1b301079-8b0e-4f50-9647-5127bc59afdd)

* Leave the **ISO Image** field blank.
* Add a name to your virtual machine.
* Select **Type:** *Linux* and **Version:** *Oracle Linux*.

In the next screen, allocate at least **8 GB of RAM** and **4 CPUs**.

In **Virtual Hard Disk**, select the option **Use an existing virtual hard disk file**, as shown in the figure below, and choose the blueprint's virtual disk.

![image 1](https://github.com/user-attachments/assets/4f261574-096b-4fb7-a7b0-66e5d739f297)

Review your settings and complete the creation of the virtual machine.

Once the virtual machine is created, click on it, go to **Settings → Network**, and in the **Attached to** field, select the option **Bridged Adapter**.

![image 2](https://github.com/user-attachments/assets/21452e19-deb6-4430-b0c9-8537ba19e509)

Now the virtual machine can be started with the following credentials:

* **Username:** `openran-br`
* **Password:** `openran-br`

# Preparing ns-3

To run the first example, go to the main **ns-3** directory:

```bash
cd ~/ns-3-dev/
```

Then, configure and start building **ns-3** with the following command:

```bash
./config_build_ns3.sh 
```

If everything is correct, the output will be similar to the image below.

![image 3](https://github.com/user-attachments/assets/354b4de2-bb2e-4de1-ab28-c4cfca0eba89)

If an error occurs, try cleaning **ns-3** with the command: `./ns3 clean`. Then, run the configuration and build process again.

# Running NORI

Now we can run the **NORI** examples. The first example will be **nori-rl-sample-sched**. This scenario includes a **gNB** and **four UEs**, organized to simulate **two slices**, with **two UEs assigned to each slice**. The goal is to demonstrate network slicing in the simulated environment, where different UE groups share the same gNB but operate in distinct slices with specific network configurations.

```bash
./run_nori_rl_sched.sh
```

The expected output is shown below:

![image 4](https://github.com/user-attachments/assets/febf4699-2b6b-40e8-9e5c-b38bc08ce605)

If you receive a **SETUP-RESPONSE-SUCCESS** message, it indicates that the setup phase was completed successfully.

# Running the xApp

Open a second terminal to work with the **xApp**. Then, navigate to the xApp directory:

```bash
cd ~/xapp-nori
```

Install **Grafana** and **InfluxDB** by running the following script:

```jsx
./install_influx_grafana.sh
```

**InfluxDB** will be available on port **30086** of the virtual machine, and **Grafana** on port **30085**.

To access them, paste the address into your browser, replacing `YOUR_IP` with your machine's IP:

* [http://YOUR\_IP:30086/](http://200.239.93.185:30086/) – InfluxDB
* http\://YOUR\_IP:30085/ – Grafana

Credentials to access the dashboards:

* **Username:** `admin`
* **Password:** `admin1234`

After logging into Grafana, follow the steps below to import the dashboard:

1. In the upper-left corner, click the **`+`** icon.
2. Select **"Import Dashboard"**.
3. Import the file `dashboard_openran.json`, available in `~/xapp-nori`, if you want to use the pre-built dashboards.

![Captura_de_tela_de_2025-05-15_23-01-16](https://github.com/user-attachments/assets/222af678-2521-4493-a76b-ff27b2f95374)

Then, the **xApp** can be executed. On the first run, the deploy process might take a bit longer as all dependencies will be downloaded.

```bash
./update_xapp.sh
```

To make the **xApp** perform a subscription, run the following script:

```bash
./resubscribe.sh
```

In the **ns-3** terminal, you will see encoded **RIC Indication** data and the **RIC Control** messages that were sent. Wait a few seconds and the message flow will begin appearing in the terminal log.

![image 5](https://github.com/user-attachments/assets/7313eede-a449-4aa0-a6d8-5e16f2d9393a)

# Troubleshooting

1. If an error occurs when running the `run_nori_rl_sched` example, try cleaning the **ns-3** build with:

   ```bash
   ./ns3 clean
   ```

   Then, rebuild using the script:

   ```bash
   ./config_build_ns3.sh
   ```

2. If, even after starting the xApp subscription using `resubscribe.sh`, the **ns-3** log remains stuck on **E2-SETUP-SUCCESS**, follow these steps:

   * Stop the simulation.
   * Redeploy the RIC using the commands below inside the `~/xapp-nori` directory:

   ```bash
   ./redeploy_ric.sh
   ./update_xapp.sh
   ```

---

# Contact

* **Email:** [[andrey.oliveira@itec.ufpa.br](mailto:andrey.oliveira@itec.ufpa.br)]