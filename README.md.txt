# Privacy-Preserving Network Anomaly Detection

This project implements a privacy-preserving intrusion detection system
that performs anomaly detection directly on encrypted network traffic
features using homomorphic encryption.

## Technologies Used
- Machine Learning: Isolation Forest
- Cryptography: Homomorphic Encryption (CKKS using TenSEAL)
- Dataset: NSL-KDD

## Project Structure
- src/: Source code
- data/: Dataset files (not uploaded)
- results/: Experimental results

## How to Run
1. Install dependencies:
   pip install -r requirements.txt

2. Train plaintext baseline:
   python src/train_plaintext.py

3. Run encrypted inference:
   python src/encrypted_scoring.py

4. Compare performance:
   python src/compare_plain_vs_encrypted.py

## Note
Place KDDTrain+.txt and KDDTest+.txt inside the data/ folder before running.
