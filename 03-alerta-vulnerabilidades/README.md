# >_ Alerta de vulnerabilidades com IA local

Consulta diariamente o catálogo de falhas exploradas da CISA (KEV), filtra por fabricante e envia um resumo em português para o Telegram e o Discord.
O resumo é feito por um modelo de IA que roda no meu próprio computador.

## Como funciona

```
Agendamento > Catálogo CISA KEV > Separar itens > Filtro de fabricante
  > Filtro de data > Remover repetidos > Resumo com IA local > Montar aviso
      ├> Telegram
      └> Discord
```

## Arquitetura

| Parte | Função |
|---|---|
| Notebook (Arch Linux) | Executa o n8n em Docker |
| PC com GPU (Windows) | Executa o Ollama com o modelo `gemma3:4b` |
| Tailscale | Liga os dois por uma rede privada, sem expor a IA na internet |

## O que pratiquei

▸ Tratamento de uma lista com mais de mil registros\
▸ Filtros por fabricante e data\
▸ Controle do que já foi avisado, pelo código da CVE\
▸ Integração com modelo de IA local por API\
▸ Envio para dois canais ao mesmo tempo

## Para usar

1. Instale o Ollama e baixe o modelo: `ollama pull gemma3:4b`.
2. Importe o arquivo `.json` desta pasta no n8n.
3. Troque `SEU_ENDERECO` pelo endereço da máquina com o Ollama e `SEU_CHAT_ID` pelo ID da sua conversa no Telegram.
4. Crie as credenciais do bot do Telegram e do webhook do Discord.
5. Ajuste os fabricantes no filtro e publique o fluxo.

## Limitações

▸ O resumo é gerado por IA e pode conter erros. Confira sempre a CVE na fonte oficial.\
▸ O n8n e a máquina da IA precisam estar ligados no horário agendado.

## Fonte

[Known Exploited Vulnerabilities Catalog, CISA](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)
