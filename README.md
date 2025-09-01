# Telecom Network Project

## Project Description
This project demonstrates a simple **Telephone Network and Multiplexing analysis** using synthetic data.  
It includes:
- Telephone network topologies
- Multiplexing techniques (FDM, TDM, WDM)
- PCM parameters (sampling rate, quantization bits)
- Numerical dataset for analysis

## Dataset
The dataset (`telecom_data.csv`) contains **1000 rows** with the following fields:
- `User_ID`: Unique identifier for user
- `Call_Duration_sec`: Call duration in seconds
- `Topology`: Network topology used (Star, Ring, Bus, Mesh)
- `Multiplexing`: Multiplexing type (FDM, TDM, WDM)
- `Bandwidth_kHz`: Allocated bandwidth in kHz
- `Sampling_Rate_kHz`: Sampling rate for PCM in kHz
- `Quantization_Bits`: Number of bits used for PCM quantization

## Project Structure
```
telecom_network_project/
│── dataset/
│   └── telecom_data.csv
│── src/
│   └── main.py
│── requirements.txt
│── README.md
```

## Installation & Usage
1. Clone the project and navigate inside the folder:
   ```bash
   cd telecom_network_project
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Run the project:
   ```bash
   python src/main.py
   ```

## Output
- Basic statistics of the dataset
- Multiplexing distribution (FDM/TDM/WDM)
- Average bandwidth usage per multiplexing type
