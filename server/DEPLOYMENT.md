# Deploying the Dealership app in the IBM Skills Network lab

Run every command below in the lab's terminal (the Code Engine lab, after you
click **Create project** and open a terminal). Copy one block at a time.

## 1. Get the code

```bash
cd /home/project
git clone https://github.com/MohammedAAlsaeed/xrwvm-fullstack_developer_capstone.git
cd xrwvm-fullstack_developer_capstone/server
```

## 2. Dealers/reviews API (Node + MongoDB)

```bash
cd /home/project/xrwvm-fullstack_developer_capstone/server/database
docker build . -t nodeapp
docker-compose up -d
```

Open **Skills Network Toolbox > Launch Application > port 3030**. Copy the URL
that opens (it looks like `https://<you>-3030.theiadockernext-1-labs-prod-theiak8s-4-tor01.proxy.cognitiveclass.ai`).
Check it works by adding `/fetchDealers` to it.

## 3. Sentiment analyzer (Code Engine)

```bash
cd /home/project/xrwvm-fullstack_developer_capstone/server/djangoapp/microservices
docker build . -t us.icr.io/${SN_ICR_NAMESPACE}/senti_analyzer
docker push us.icr.io/${SN_ICR_NAMESPACE}/senti_analyzer
ibmcloud ce application create --name sentianalyzer --image us.icr.io/${SN_ICR_NAMESPACE}/senti_analyzer --registry-secret icr-secret --port 5000
```

The last command prints a URL ending in `.codeengine.appdomain.cloud`. Check it
works by opening `<that URL>/analyze/Fantastic%20services`.

## 4. Point Django at the two services

Replace the two placeholders with the URLs from steps 2 and 3 (keep the `/` at
the end of the sentiment URL):

```bash
cd /home/project/xrwvm-fullstack_developer_capstone/server
cat > djangoapp/.env <<'ENV'
backend_url=PASTE_PORT_3030_URL_HERE
sentiment_analyzer_url=PASTE_CODE_ENGINE_URL_HERE/
ENV
cat djangoapp/.env
```

## 5. Build and deploy the Django app

```bash
cd /home/project/xrwvm-fullstack_developer_capstone/server
MY_NAMESPACE=$(ibmcloud cr namespaces | grep sn-labs-)
echo $MY_NAMESPACE
docker build -t us.icr.io/$MY_NAMESPACE/dealership .
docker push us.icr.io/$MY_NAMESPACE/dealership
sed -i "s|your_namespace|$MY_NAMESPACE|" deployment.yaml
kubectl apply -f deployment.yaml
kubectl get pods
```

Wait until the pod shows `Running`, then:

```bash
kubectl port-forward deployment.apps/dealership 8000:8000
```

Leave that running, then open **Skills Network Toolbox > Launch Application >
port 8000**. The URL that opens is your **deployment URL** (Task 24).

## 6. Create a user on the deployed app

The deployed app has a fresh database. Either sign up at `<deployment URL>/register`,
or create an admin user in a second terminal:

```bash
kubectl exec -it deployment.apps/dealership -- python manage.py createsuperuser
```

## If something goes wrong

* `kubectl logs deployment.apps/dealership` shows Django errors.
* After changing code: rebuild + push the image (step 5), then
  `kubectl rollout restart deployment.apps/dealership`.
* "DisallowedHost" error: the lab URL must end in `.cognitiveclass.ai`
  (already allowed in `djangoproj/settings.py`).
