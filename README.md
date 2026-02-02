# Turn off swap, install k3s

As root:

```vi /etc/fstab```

Comment out the SWAP entry.
After saving the file, disable SWAP by running:

```swapoff -a```

Check the memory:

```free -m```

Install k3s:

```curl -sfL https://get.k3s.io | sh -    ```

Permission for user:

```mkdir -p .kube```
```sudo cp /etc/rancher/k3s/k3s.yaml .kube/config```
```sudo chown $(id -u):$(id -g) ~/.kube/config```
```chmod 600 ~/.kube/config```
```echo 'export KUBECONFIG=~/.kube/config' >> ~/.bashrc```
```source ~/.bashrc```

# Preserve source IP

```
kubectl edit svc traefik -n kube-system
externalTrafficPolicy: Local
```

# CloudflareD

```
curl -fsSL https://pkg.cloudflare.com/cloudflare-main.gpg | sudo tee /usr/share/keyrings/cloudflare-main.gpg >/dev/null
echo "deb [signed-by=/usr/share/keyrings/cloudflare-main.gpg] https://pkg.cloudflare.com/cloudflared $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/cloudflared.list
apt update && apt install cloudflared
cloudflared tunnel login
cloudflared tunnel create my-tunnel
kubectl create secret generic tunnel-credentials --from-file=credentials.json=.cloudflared/5abbf157-6a52-46b0-803e-14cd9695a95e.json
kubectl apply -f cloudflared.yaml
cloudflared tunnel route dns my-tunnel "*.marcinkopanski.com"
```

# Whoami pod

```
kubectl apply -f whoami.yaml
kubectl get deployment
kubectl get pods -o wide
kubectl get svc
kubectl describe ingress whoami-ingress
curl --header "Host: whoami.marcinkopanski.com" 10.0.0.10
```

# If not working after creating tunnel

Try forcing your machine to forget the old "NXDOMAIN" result:
- Linux (Systemd): sudo resolvectl flush-caches
- macOS: sudo killall -HUP mDNSResponder
- Windows: ipconfig /flushdns

# Force HTTPS (Security)

Go to the Cloudflare Dashboard > SSL/TLS > Edge Certificates.
Turn on Always Use HTTPS.