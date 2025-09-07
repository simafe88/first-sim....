# first-sim....
just testing 
# Install & load packages
packages <- c("ggplot2")
lapply(packages, function(p) if (!require(p, character.only = TRUE)) install.packages(p))

# ---- Simulate patient lab data ----
set.seed(2025)
patients <- data.frame(
  PatientID    = paste0("P", 1:20),
  Hemoglobin   = rnorm(20, mean = 14, sd = 1.2),
  Glucose      = rnorm(20, mean = 100, sd = 15),
  Cholesterol  = rnorm(20, mean = 190, sd = 25)
)

# ---- Compute distance matrix ----
dist_matrix <- dist(patients[, -1], method = "euclidean")

# ---- Perform hierarchical clustering ----
hc <- hclust(dist_matrix, method = "ward.D2")

# ---- Plot dendrogram ----
plot(hc, labels = patients$PatientID,
     main = "Hierarchical Clustering of Patients",
     xlab = "Patients", ylab = "Distance", sub = "")

# ---- Cut tree into 3 clusters ----
groups <- cutree(hc, k = 3)
rect.hclust(hc, k = 3, border = "red")
