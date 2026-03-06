# Regras de Negócio

- RdN01 **Permissão de Gestão da Agenda (Restrição)**: A atividade de criar, alterar ou cancelar um agendamento médico só pode ser realizada por indivíduos que estejam previamente cadastrados e vinculados ao grupo de cuidado específico do paciente. Pessoas fora do grupo não possuem acesso de leitura ou escrita.

- RdN02 **Prevenção de Conflitos de Rotina (Premissa)**: Durante a organização da agenda do paciente, não é permitido sobrepor dois eventos de saúde no mesmo intervalo de tempo, garantindo que o paciente consiga comparecer aos compromissos sem choques de horário.

- RdN03 **Histórico Imutável (Restrição)**: Após a data e o horário de uma consulta terem passado, o evento passa para o status de "Histórico" e os cuidadores não podem mais alterar os dados originais do agendamento (como data ou especialidade), garantindo a integridade do prontuário/histórico de acompanhamento.

- RdN04 **Controle de Permissão por Agendamento (Restrição de Segurança)**: Durante a criação de um novo evento na agenda, o usuário autor do registro tem o direito de configurar as permissões de acesso daquele agendamento específico. Ele deve poder escolher explicitamente quais outros membros da rede de apoio terão autorização para editar ou excluir aquele compromisso, prevenindo modificações acidentais ou não autorizadas por terceiros.

- RdN05 **Privilégio de Escrita do Administrador (Premissa de Segurança)**: O usuário que detém o perfil de "Administrador da Rede" (ADM) possui privilégios globais e absolutos sobre a agenda do paciente sob seus cuidados. O ADM é totalmente isento das restrições de edição e exclusão configuradas na regra de permissão por agendamento (RdN04), podendo alterar ou apagar qualquer evento independentemente de quem o criou ou de quais restrições foram definidas no momento da criação.