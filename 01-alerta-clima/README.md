# >_ Alerta de clima

Consulta a temperatura de Manaus em horário agendado e envia uma mensagem diferente no Discord conforme o calor.

## Como funciona

```
Agendamento > API Open-Meteo > Condição (temperatura)
                                 ├ acima do limite  > mensagem de calor  ┐
                                 └ abaixo do limite > mensagem normal    ┴> Discord
```

## O que pratiquei

▸ Consumo de API REST e leitura de JSON\
▸ Expressões do n8n para montar textos com dados\
▸ Condição com dois caminhos\
▸ Agendamento e envio por webhook

## Para usar

1. Importe o arquivo `.json` desta pasta no n8n.
2. Crie uma credencial de webhook do Discord e selecione no último nó.
3. Ajuste a cidade na URL da API e o limite de temperatura na condição.
4. Publique o fluxo.
