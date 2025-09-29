# 🚀 DevOps Project: Flask on Kubernetes with Jenkins CI/CD

This project demonstrates a **complete DevOps workflow** using a simple Flask application.  
It covers containerization, Kubernetes deployment, and CI/CD automation with Jenkins.

---

## 📂 Project Structure
devops-k8s-flask/
├─ app.py # Flask application
├─ requirements.txt # Python dependencies
├─ Dockerfile # Docker image build instructions
├─ Jenkinsfile # Jenkins pipeline (Build → Push → Deploy)
├─ k8s/
│ ├─ deployment.yaml # Kubernetes Deployment manifest
│ └─ service.yaml # Kubernetes Service manifest
├─ .gitignore # Ignored files

yaml
Copy code

---

## ⚙️ Workflow
1. **Flask Application**  
   A simple Python Flask app with a health check endpoint (`/healthz`).

2. **Docker**  
   The app is containerized with a lightweight Python base image.

3. **Kubernetes**  
   - `Deployment` manages replicas of the Flask app.  
   - `Service` exposes the app using `NodePort`.  

4. **Jenkins Pipeline**  
   - **Build** → Create Docker image.  
   - **Push** → Push image to DockerHub.  
   - **Deploy** → Apply Kubernetes manifests using `kubectl`.  

---

## 🔧 How to Run Locally
```bash
# 1. Clone the repository
git clone https://github.com/YOUR_USERNAME/devops-k8s-flask.git
cd devops-k8s-flask

# 2. Build Docker image
docker build -t flask-app .

# 3. Run container locally
docker run -p 5000:5000 flask-app


🚀 Deploying to Kubernetes
bash
Copy code
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml
🔗 CI/CD with Jenkins
Configure a Jenkins pipeline using the included Jenkinsfile.

Add your DockerHub credentials in Jenkins as dockerhub-creds.

Ensure Jenkins agent has Docker and kubectl installed.

✅ Endpoints
/ → Returns a welcome message.

/healthz → Health check endpoint.










