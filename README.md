## Endpoints da Aplicação

- **POST/AGENDAR** : Recebe um ComunicacaoInDTO no payload com os dados de um agendamento de comunicação.
Se o objeto DTO estiver correto, seta o status do envio para PENDENTE, faz a conversão para 
entidade e salva no banco de dados. A entidade de retorno, é mapeada para um ComunicacaoOutDTO
e exibida ao client.


- **GET/** : Recebe um parâmetro de filtro na URL, chamado emailDestinatario (String).
Busca na tabela de comunicação o registro relacionado a esse email e retorna o objeto
ComunicacaoOutDTO contendo os dados do registro, ao client.


- **PATCH/CANCELAR** : Também recebe um parâmetro de filtro na URL, chamado emailDestinatario (String).
Busca na tabela de comunicação o registro relacionado a esse email e atualiza o status para CANCELADO,
persistindo o registro atualizado no banco de dados. Depois, retorna o objeto ComunicacaoOutDTO contendo os dados do registro,
ao client.