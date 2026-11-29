# AI Cybersecurity Assistant

An educational AI-powered cybersecurity assistant built using Python and Google Colab. The project combines rule-based threat detection, Decision Tree classification, and a Neural Network to identify potential cybersecurity threats and classify suspicious login activity.

## Project Overview

The AI Cybersecurity Assistant demonstrates how artificial intelligence and machine learning can support basic cybersecurity threat identification.

It analyzes:
- Suspicious messages and potential phishing indicators.
- Malware-related keywords.
- Ransomware-related keywords.
- Login activity using machine-learning models.
- Overall security risk and human-review requirements.

## Key Features

- **Rule-Based Detection:** Identifies phishing, malware, and ransomware indicators using predefined keywords.
- **Decision Tree:** Classifies login activity as Normal or Suspicious.
- **Neural Network:** Performs login-activity classification using TensorFlow/Keras.
- **Data Cleaning:** Handles missing values and duplicate records.
- **Privacy Protection:** Masks email addresses, account IDs, and IP-like identifiers.
- **Risk Assessment:** Categorizes activity into Low, Medium, and High risk.
- **Human Review:** Flags high-risk, conflicting, or low-confidence results.
- **Visualization:** Displays model comparison and feature importance graphs.

## Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Scikit-learn
- TensorFlow / Keras
- Matplotlib

## Project Structure

```text
AI-Cybersecurity-Assistant/
│
├── AI_Cybersecurity_Assistant.ipynb
│
├── message_data.csv
├── login_data.csv
├── final_cybersecurity_results.csv
│
├── AI_Cybersecurity_Assistant_Updated_Final_Report.pdf
│
└── README.md
```

## Machine Learning Models

Two machine-learning models were implemented and compared.

| Model | Test Accuracy |
|---|---:|
| Decision Tree | 91.67% |
| Neural Network | 88.33% |

The Decision Tree achieved higher accuracy on the generated test dataset.

## Dataset Information

This project uses synthetic demonstration datasets generated in Google Colab because faculty-provided CSV files were not available during implementation.

- Message dataset: 200 records.
- Login dataset: 300 records.
- Login classification: Normal and Suspicious.

**Note:** The login labels were generated using a predefined heuristic. Therefore, the reported model accuracy is illustrative and does not represent real-world cybersecurity detection performance.

## Risk Classification

| Risk Level | Recommended Action |
|---|---|
| Low | Continue normal monitoring |
| Medium | Verify activity and monitor |
| High | Escalate for authorized human review |

## How to Run the Project

1. Open the `AI_Cybersecurity_Assistant.ipynb` notebook.
2. Upload or open it in Google Colab.
3. Install any missing dependencies if required.
4. Run the notebook cells sequentially.
5. Review the model predictions, charts, and final scenario results.

## Project Report

The detailed project report is available here:

`AI_Cybersecurity_Assistant_Updated_Final_Report.pdf`

## Limitations

- The datasets are synthetic and relatively small.
- The rule-based detector uses predefined keywords.
- Model performance on synthetic data may not generalize to real-world threats.
- Predictions should not be treated as guaranteed security conclusions.

## Responsible AI and Ethics

This project is intended for educational and defensive cybersecurity purposes only.

- Uses synthetic demonstration data.
- Protects identifiers through masking.
- Does not test unauthorized systems.
- Requires human verification before significant security actions.

## Conclusion

The project demonstrates an integrated approach to basic cybersecurity threat identification using rule-based detection and machine-learning techniques. It highlights the importance of explainability, privacy, risk assessment, and human oversight in AI-assisted cybersecurity.

---

**Project:** AI Cybersecurity Assistant  
**Domain:** Artificial Intelligence and Cybersecurity  
**Platform:** Python / Google Colab
