# ☸️ Orquestração de Contêineres com K3s (Kubernetes Simplificado)

O **K3s** é uma distribuição **leve e simplificada do Kubernetes**, criada pela **Rancher Labs**, projetada para ambientes com recursos limitados — como **IoT, edge computing, laboratórios e pequenos clusters**.  
Ele mantém toda a essência do Kubernetes, mas com menos complexidade e consumo de recursos.

---

## 📖 O que é Kubernetes?

O **Kubernetes** é uma plataforma de **orquestração de contêineres** que automatiza o **deploy, escalonamento e gerenciamento** de aplicações em contêineres (como Docker).  
Pense nele como um **“maestro”** que coordena vários contêineres para que funcionem em harmonia.

➡️ **Figura mental**:
- Sem Kubernetes → cada contêiner é gerenciado manualmente.  
- Com Kubernetes → você define o estado desejado e o sistema garante que tudo funcione conforme o planejado.

---
## 🧩 O que é o K3s?

O **K3s** é uma versão **compacta e otimizada** do Kubernetes, ideal para quem quer aprender, testar ou rodar aplicações em ambientes menores.  
Ele é:
- **Fácil de instalar** (um único comando).  
- **Rápido e leve**, com binário único.  
- **Compatível** com APIs e ferramentas do Kubernetes padrão.  
- **Perfeito para edge computing e dispositivos embarcados**.

---

## 🔑 Conceitos principais
- **[Cluster](ca://s?q=O_que_e_um_cluster_no_Kubernetes)** → Conjunto de máquinas (nós) que trabalham juntas.  
- **[Node](ca://s?q=O_que_e_um_node_no_Kubernetes)** → Cada máquina dentro do cluster.  
- **[Pod](ca://s?q=O_que_e_um_pod_no_Kubernetes)** → Unidade mínima de execução, que contém um ou mais contêineres.  
- **[Deployment](ca://s?q=O_que_e_um_deployment_no_Kubernetes)** → Define como os pods devem ser criados e atualizados.  
- **[Service](ca://s?q=O_que_e_um_service_no_Kubernetes)** → Expõe os pods para acesso interno ou externo.  
- **[Ingress](ca://s?q=O_que_e_um_ingress_no_Kubernetes)** → Controla o acesso HTTP/HTTPS às aplicações.

## 📊 Fluxo do Kubernetes (K3s)

O diagrama abaixo ilustra o fluxo de funcionamento do K3s — uma versão leve e simplificada do Kubernetes:

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/69b8d9b6-fe39-48f6-bfd4-24a35ae4f3b4" />




        
