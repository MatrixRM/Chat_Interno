# Chat interno — Python e TCP

Protótipo de comunicação cliente-servidor para estudar redes, sockets TCP e concorrência com threads em Python.

## Estrutura
- `server.py`: servidor TCP e distribuição de mensagens entre clientes.
- `client.py`: cliente de terminal com recebimento de mensagens em thread separada.

## Execução local
Requer Python 3, sem bibliotecas externas. Em um ambiente de teste isolado, configure o servidor para escutar apenas em `127.0.0.1`, execute `python server.py` e abra outro terminal para `python client.py`.

## Limitações
Protótipo educacional sem autenticação, criptografia ou protocolo robusto de mensagens. O handshake de identificação e o encerramento de conexões precisam de revisão. Não exponha a porta na internet nem utilize para informações confidenciais. A execução não foi validada nesta revisão.
