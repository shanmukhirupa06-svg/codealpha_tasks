# Import required functions
from sklearn.metrics import roc_curve, auc

# Calculate ROC curve values
fpr, tpr, thresholds = roc_curve(y_test, y_probability)

# Calculate AUC
roc_auc_value = auc(fpr, tpr)

# Draw ROC curve
plt.figure(figsize=(7, 5))

plt.plot(
    fpr,
    tpr,
    label=f"ROC Curve (AUC = {roc_auc_value:.2f})"
)

# Draw random classifier line
plt.plot([0, 1], [0, 1], linestyle="--", label="Random Classifier")

plt.xlabel("False Positive Rate")
plt.ylabel("True Positive Rate")
plt.title("ROC Curve - Credit Scoring Model")

plt.legend()
plt.grid()
plt.show()