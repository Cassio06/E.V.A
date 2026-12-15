# E.V.A.

**Entidade Virtual Adaptativa** é meu projeto de uma assistente pessoal **local-first**, com núcleo em Java, pensada para reunir informações da minha rotina, da revenda de hardware e do homelab.

**Fase atual — MARK 0 · Fundação.** O primeiro marco é colocar uma aplicação mínima em execução no homelab, com testes, integração contínua e uma imagem Docker.

## O que a E.V.A. deve fazer

A primeira versão de uso começa pela rotina: registrar hábitos, treinos, metas e check-ins. Depois, a proposta é integrar o Lote a Lote e o Proxmox para que a assistente reúna, em um resumo da manhã, informações que hoje consulto em lugares diferentes.

Um resumo futuro poderia mostrar o foco de estudo do dia, um produto parado em estoque e um aviso de falha no backup da madrugada.

## Como a proposta funciona

A interpretação em linguagem natural entra depois que o núcleo estiver pronto. O modelo propõe uma ação, e o núcleo Java valida os dados, aplica as regras de permissão e pede confirmação quando necessário. As decisões e os resultados ficam registrados para auditoria. A arquitetura também prevê comandos diretos e rotinas agendadas que funcionam sem o modelo.

Esse desenho é a base da minha proposta de TCC em Engenharia de Software. Quero avaliar se a separação entre interpretação e execução reduz ações indevidas sem bloquear pedidos legítimos com frequência.

## Primeiras etapas

| Etapa | Entrega planejada |
| --- | --- |
| **MARK 0 · Fundação** | Aplicação mínima em Spring Boot, testes automatizados, build e imagem Docker no GitHub Actions, e execução no homelab. |
| **MARK I · Rotina** | API em Java com autenticação e persistência em PostgreSQL para hábitos, treinos, metas e check-ins. |
| **MARK II · Painel** | Interface web responsiva para consultar e atualizar a rotina pelo celular ou computador. |
| **Etapas seguintes** | Integrações, resumos automáticos, ferramentas com autorização e auditoria, e interação em linguagem natural. |

## Histórico

A fase original da E.V.A. foi um sistema de controle de estoque criado para estudar Java e persistência. Ela está em [eva-legado](https://github.com/Cassio06/eva-legado), com a [MARK II da fase de estoque](https://github.com/Cassio06/eva-legado/tree/eva/mark-ii) em sua própria branch.

## Licença

[MIT](LICENSE)
