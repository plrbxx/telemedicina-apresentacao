# Apresentacao publica - Zaventus Gestao Telemedicina

Material preparado para apresentar o sistema de telemedicina em um repositorio publico, com screenshots reais e descricao objetiva das funcionalidades.

![Tela de login do sistema](assets/screenshots/01-login.png)

## Visao geral

O Zaventus Gestao Telemedicina centraliza a operacao clinica em um fluxo unico: usuarios acessam por perfil, a equipe gerencia pacientes e medicos, registra exames, emite laudos e prescricoes, acompanha auditoria e libera resultados para o paciente.

## 1. Login e acesso por perfil

O acesso ao sistema usa e-mail e senha, com controle de usuarios ativos e perfis como administrador, suporte, medico e paciente.

![Login do sistema](assets/screenshots/01-login.png)

Funcionalidades:

- Autenticacao por e-mail e senha.
- Bloqueio de usuarios inativos.
- Auditoria de login aceito ou negado.
- Redirecionamento por perfil de usuario.
- Interface compacta para entrada rapida no sistema.

## 2. Dashboard clinico

O dashboard administrativo resume o estado operacional da clinica: quantidade de medicos, pacientes, exames, laudos, usuarios, categorias, laudos pendentes, gargalos e SLA de entrega.

![Dashboard administrativo](assets/screenshots/02-dashboard-admin.png)

Funcionalidades:

- Indicadores de volume operacional.
- Controle de laudos pendentes.
- Identificacao de gargalos por tempo sem laudo.
- SLA medio entre exame realizado e laudo em PDF.
- Distribuicao de exames por periodo, categoria e medico.

## 3. Pacientes e prontuario

A area de pacientes concentra dados cadastrais, contatos, CPF, status e vinculo com medicos. O prontuario do paciente organiza o historico operacional em uma visao consultavel.

| Lista de pacientes | Prontuario do paciente |
| --- | --- |
| ![Lista de pacientes](assets/screenshots/03-pacientes.png) | ![Prontuario do paciente](assets/screenshots/04-prontuario-paciente.png) |

Funcionalidades:

- Cadastro e consulta de pacientes.
- Contatos por telefone, WhatsApp e e-mail.
- Status ativo ou inativo.
- Vinculo entre paciente e medico.
- Visualizacao detalhada do paciente.

## 4. Exames

O modulo de exames registra solicitacoes, paciente, medico solicitante, categoria, data do exame e status. Esse ponto alimenta o fluxo de laudos e o painel de SLA.

![Lista de exames](assets/screenshots/05-exames.png)

Funcionalidades:

- Registro de exames clinicos.
- Associacao com paciente e medico.
- Categorias de exame.
- Status operacional do exame.
- Base para acompanhamento de prazo e gargalos.

## 5. Laudos

O sistema permite criar, editar, revisar e finalizar laudos. Cada laudo fica vinculado ao exame, paciente e medico, com dados clinicos estruturados, conclusao e versoes.

| Lista de laudos | Detalhe do laudo |
| --- | --- |
| ![Lista de laudos](assets/screenshots/06-laudos.png) | ![Detalhe do laudo](assets/screenshots/07-laudo-detalhe.png) |

Funcionalidades:

- Laudo vinculado ao exame.
- Campos clinicos estruturados.
- Conclusao e recomendacoes.
- Finalizacao do laudo.
- Historico de versoes e PDF.

## 6. Prescricoes

A area de prescricoes organiza orientacoes e receituarios por paciente e medico. Ela complementa a jornada assistencial depois da avaliacao clinica.

![Lista de prescricoes](assets/screenshots/08-prescricoes.png)

Funcionalidades:

- Cadastro de prescricoes.
- Vinculo com paciente e medico.
- Controle de status.
- Consulta historica por perfil autorizado.
- Apoio ao acompanhamento remoto.

## 7. Medicos e usuarios

A administracao gerencia medicos, usuarios internos, suporte e pacientes. O cadastro medico inclui CRM, UF, especialidade, contatos e configuracoes ligadas a certificado digital.

| Medicos | Usuarios |
| --- | --- |
| ![Lista de medicos](assets/screenshots/09-medicos.png) | ![Lista de usuarios](assets/screenshots/10-usuarios.png) |

Funcionalidades:

- Cadastro de medicos com CRM e especialidade.
- Gestao de administradores, suporte, medicos e pacientes.
- Status ativo ou inativo.
- Contatos operacionais.
- Base para controle de permissao por perfil.

## 8. Sistema e auditoria

O sistema possui configuracoes de idioma, fuso horario, integracoes e assinatura digital. A auditoria registra eventos relevantes para rastreabilidade.

| Configuracoes do sistema | Auditoria |
| --- | --- |
| ![Configuracoes do sistema](assets/screenshots/11-sistema.png) | ![Auditoria do sistema](assets/screenshots/12-auditoria.png) |

Funcionalidades:

- Idioma principal da aplicacao.
- Fuso horario operacional.
- Configuracoes de integracao.
- Parametros para assinatura digital.
- Auditoria de eventos, logins, alteracoes e acoes sensiveis.

## 9. Portal do paciente

O paciente acessa um portal proprio para consultar resultados finalizados e baixar o PDF do laudo, sem entrar nos modulos administrativos.

| Resultados do paciente | Resultado detalhado |
| --- | --- |
| ![Portal do paciente](assets/screenshots/13-portal-paciente.png) | ![Resultado do paciente](assets/screenshots/14-resultado-paciente.png) |

Funcionalidades:

- Lista de laudos finalizados.
- Visualizacao do resultado.
- Download de PDF.
- Acesso separado para paciente.
- Jornada simples para consulta remota.

## Resumo funcional

| Area | O que o sistema entrega |
| --- | --- |
| Acesso | Login por e-mail, perfil e usuario ativo. |
| Dashboard | Indicadores clinicos, gargalos, SLA e volume de exames. |
| Pacientes | Cadastro, contatos, status, medicos vinculados e prontuario. |
| Exames | Registro de exames, categorias, status e medico solicitante. |
| Laudos | Edicao, finalizacao, versoes, conclusao e PDF. |
| Prescricoes | Receituarios e orientacoes vinculados ao atendimento. |
| Medicos | CRM, especialidade, contatos e certificado digital. |
| Usuarios | Administradores, suporte, medicos e pacientes. |
| Sistema | Idioma, fuso, integracoes, assinatura e auditoria. |
| Portal | Resultados finalizados e PDF para o paciente. |

