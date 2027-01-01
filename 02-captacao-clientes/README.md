# >_ Captação de clientes

Pequenos negócios perdem clientes quando o contato fica anotado no papel ou demora a ser respondido.
Este fluxo recebe o pedido por formulário, guarda os dados em uma tabela e avisa a equipe na hora, destacando os urgentes.

## Como funciona

```
Formulário > Tabela "leads" > É urgente?
                                ├ sim > "Lead urgente" ┐
                                └ não > "Novo lead"    ┴> Discord
```

## O que pratiquei

▸ Recebimento de dados por formulário\
▸ Armazenamento em tabela\
▸ Separação por prioridade\
▸ Aviso em tempo real

## Para usar

1. No n8n, crie uma Data Table chamada `leads` com as colunas de texto `nome`, `whatsapp`, `servico`, `urgente` e `mensagem`.
2. Importe o arquivo `.json` desta pasta e selecione a tabela criada.
3. Crie uma credencial de webhook do Discord.
4. Execute o fluxo e envie um teste com dados fictícios.

## Próximos passos

▸ Trocar a tabela interna pelo Google Planilhas
