# Escola Tech — Infraestrutura Cloud Resiliente e Elástica (AWS)

Implementação de arquitetura web de alta disponibilidade, tolerante a falhas e orientada a FinOps na **Amazon Web Services (`us-east-1`)** para a plataforma de ensino **Escola Tech**. O projeto substitui a hospedagem local monolítica por uma topologia distribuída Multi-AZ, capaz de absorver picos repentinos de tráfego durante campanhas de matrícula e reduzir custos computacionais fora do horário comercial.

---

## 1. Visão Geral da Arquitetura

A solução adota o padrão de camadas isoladas em rede privada, eliminando pontos únicos de falha (SPOF) e exposição direta de servidores de aplicação à internet pública.

```text
                         [ Tráfego de Alunos (Internet) ]
                                        │
                                   HTTP (TCP/80)
                                        ▼
                 ┌─────────────────────────────────────────────┐
                 │      Application Load Balancer (ALB)        │
                 │  Subnets Públicas (AZ-1a / AZ-1b) · SG-ALB  │
                 └──────────────────────┬──────────────────────┘
                                        │
                       Roteamento Interno (Exclusivo SG-ALB)
                 ┌──────────────────────┴──────────────────────┐
                 ▼                                             ▼
   ┌───────────────────────────┐                 ┌───────────────────────────┐
   │  Availability Zone 1a     │                 │  Availability Zone 1b     │
   │  Subnet Privada           │                 │  Subnet Privada           │
   │  ┌─────────────────────┐  │                 │  ┌─────────────────────┐  │
   │  │ EC2 Web Server      │  │                 │  │ EC2 Web Server      │  │
   │  │ t3.micro · Nginx    │  │                 │  │ t3.micro · Nginx    │  │
   │  │ SG-EC2 (Least Priv) │  │                 │  │ SG-EC2 (Least Priv) │  │
   │  └─────────────────────┘  │                 │  └─────────────────────┘  │
   └───────────────────────────┘                 └───────────────────────────┘
                 ▲                                             ▲
                 └──────────────────────┬──────────────────────┘
                                        │
             [ Auto Scaling Group (Min: 2 | Desired: 2 | Max: 6) ]
             ├── Target Tracking Policy: CPU Utilization @ 50%
             └── Scheduled Actions: Scale-in (Madrugada) / Scale-out (Comercial)

