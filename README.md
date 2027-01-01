# >_ automacoes-n8n

Automações criadas com n8n para coletar dados, tomar decisões e avisar as pessoas certas.
Foco em automação e dados, a caminho de aplicações em segurança da informação.

## Projetos

| Projeto | O que resolve | Ferramentas |
|---|---|---|
| [01 - Alerta de clima](01-alerta-clima) | Avisa no Discord conforme a temperatura em Manaus | API Open-Meteo, Discord |
| [02 - Captação de clientes](02-captacao-clientes) | Registra pedidos de orçamento e avisa na hora, com prioridade | Formulário e tabela do n8n, Discord |
| [03 - Alerta de vulnerabilidades](03-alerta-vulnerabilidades) | Monitora falhas exploradas e resume em português com IA local | CISA KEV, Ollama, Tailscale, Telegram, Discord |

## Como usar

1. Suba o n8n com Docker:

   ```bash
   docker run -d --name n8n \
     --restart unless-stopped \
     -p 127.0.0.1:5678:5678 \
     -e GENERIC_TIMEZONE=America/Manaus \
     -e TZ=America/Manaus \
     -v n8n_data:/home/node/.n8n \
     docker.n8n.io/n8nio/n8n
   ```

2. Abra `http://localhost:5678` e crie um fluxo novo.
3. Importe o arquivo `.json` da pasta do projeto.
4. Crie suas próprias credenciais. Nenhuma senha, token ou webhook é publicado aqui.

## Autor

Jorge Vieira @ Manaus, AM\
▸ [GitHub](https://github.com/JorgeVieirah)\
▸ [LinkedIn](https://www.linkedin.com/in/jorge-vieira-it-professional)
