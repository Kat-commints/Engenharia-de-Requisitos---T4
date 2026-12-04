<div align="center">

# Sistema de Gerenciamento de Salas de Aula

**Trabalho Prático IV — Engenharia de Requisitos**

Universidade Federal do Amazonas (UFAM)  
Instituto de Ciências Exatas e Tecnologia (ICET)  
Bacharelado em Engenharia de Software

**Discente:** Kathleen Carvalho Coimbra

</div>

---

## 1. Contextualização

<div align="justify">

A organização dos espaços físicos de uma instituição de ensino 
superior é fundamental para o desenvolvimento das atividades 
acadêmicas. Entretanto, a utilização de métodos convencionais 
para o gerenciamento de salas de aula, como planilhas e 
comunicados informais, pode ocasionar conflitos de horários, 
dificuldades na identificação de espaços disponíveis e falhas 
na comunicação entre os integrantes da comunidade acadêmica.

Diante dessa problemática, propõe-se um sistema de gerenciamento 
de salas de aula destinado às universidades públicas, 
possibilitando a centralização das informações relacionadas 
à disponibilidade, ocupação e reserva dos ambientes acadêmicos.

A solução consiste em uma aplicação web e mobile que permite 
a consulta de horários, o gerenciamento da grade semestral 
e a realização de reservas para atividades eventuais.

</div>

## 2. Objetivos

### 2.1 Objetivo geral

Desenvolver uma proposta de sistema que auxilie no gerenciamento 
e na distribuição das salas de aula, proporcionando maior 
organização, eficiência e acessibilidade às informações acadêmicas.

### 2.2 Objetivos específicos

- Centralizar as informações sobre a ocupação das salas;
- Facilitar a consulta de ambientes disponíveis;
- Identificar e prevenir conflitos de horários;
- Possibilitar solicitações de reservas eventuais;
- Auxiliar a coordenação no planejamento da grade semestral;
- Disponibilizar relatórios de utilização dos espaços acadêmicos;
- Melhorar a comunicação entre discentes, docentes e gestores.

---

## 3. Escopo do Sistema

<div align="justify">

O sistema contempla funcionalidades relacionadas ao gerenciamento 
dos espaços acadêmicos, desde o cadastro de usuários e salas 
até a organização dos horários e o acompanhamento das reservas.

A aplicação deverá permitir que os usuários consultem a 
disponibilidade dos ambientes, enquanto os administradores 
serão responsáveis pelo gerenciamento das informações e pela 
análise das solicitações realizadas.

O projeto concentra-se na especificação e modelagem dos 
requisitos do software, estabelecendo uma base documental 
para sua futura implementação.

</div>

## 4. Identificação dos Usuários

Os usuários foram classificados de acordo com suas 
responsabilidades e necessidades dentro do sistema.

| Perfil | Caracterização | Principais atividades |
| --- | --- | --- |
| Discente | Estudante regularmente vinculado à instituição. | Consultar horários e solicitar espaços para atividades acadêmicas. |
| Docente | Professor responsável pela realização de atividades de ensino. | Consultar a grade e solicitar salas para aulas extras, reposições, defesas e eventos. |
| Administrador | Integrante da coordenação ou secretaria acadêmica. | Gerenciar salas, organizar horários, avaliar reservas e consultar relatórios. |

---

## 5. Especificação de Requisitos

<div align="justify">

A especificação de requisitos estabelece as funcionalidades 
e características necessárias para que o sistema atenda às 
necessidades de seus usuários.

Os requisitos foram organizados em duas categorias: funcionais 
e não funcionais. Enquanto os requisitos funcionais descrevem 
os serviços oferecidos pelo software, os não funcionais 
determinam as condições de qualidade e funcionamento da solução.

</div>

### 5.1 Requisitos Funcionais

| Identificador | Funcionalidade | Especificação | Prioridade |
| --- | --- | --- | --- |
| RF-01 | Autenticação | Permitir o acesso ao sistema mediante a utilização de e-mail e senha. | Essencial |
| RF-02 | Registro de usuários | Possibilitar o cadastro de usuários por meio de e-mail, senha e categoria acadêmica. | Essencial |
| RF-03 | Encerramento de sessão | Permitir que o usuário finalize sua sessão de maneira segura. | Essencial |
| RF-04 | Administração de salas | Permitir ao administrador cadastrar, atualizar e desativar salas de aula. | Essencial |
| RF-05 | Organização da grade | Possibilitar a distribuição das turmas em salas e horários durante o semestre letivo. | Essencial |
| RF-06 | Consulta de disponibilidade | Permitir a visualização dos horários e ambientes disponíveis ou ocupados. | Essencial |
| RF-07 | Verificação de conflitos | Identificar conflitos envolvendo a utilização simultânea de salas ou a alocação de um docente em ambientes diferentes no mesmo horário. | Essencial |
| RF-08 | Solicitação de reserva | Permitir que discentes e docentes solicitem ambientes, informando data, horário, finalidade e quantidade de participantes. | Importante |
| RF-09 | Cancelamento de reserva | Possibilitar que os usuários cancelem suas próprias reservas eventuais. | Importante |
| RF-10 | Avaliação de solicitações | Permitir ao administrador aprovar ou recusar solicitações de reserva pendentes. | Importante |
| RF-11 | Envio de notificações | Comunicar aos usuários, por e-mail, alterações de salas e resultados das solicitações. | Desejável |
| RF-12 | Relatórios de utilização | Gerar relatórios referentes à ocupação das salas em determinado período. | Desejável |

### 5.2 Classificação das Prioridades

A classificação dos requisitos considera sua relevância 
para o funcionamento do sistema.

| Prioridade | Definição |
| --- | --- |
| Essencial | Requisito indispensável ao funcionamento básico do software. |
| Importante | Requisito que complementa as funcionalidades principais e contribui para a eficiência do sistema. |
| Desejável | Requisito complementar que agrega benefícios à experiência dos usuários. |

### 5.3 Requisitos Não Funcionais

| Identificador | Categoria | Especificação |
| --- | --- | --- |
| RNF-01 | Desempenho | O processo de autenticação deverá ser concluído em até dois segundos. |
| RNF-02 | Desempenho | As informações de ocupação referentes a um dia deverão ser apresentadas em até três segundos. |
| RNF-03 | Segurança | As senhas deverão ser armazenadas utilizando técnicas de hash, e a comunicação deverá ocorrer por meio do protocolo HTTPS. |
| RNF-04 | Usabilidade | Um docente sem experiência prévia deverá conseguir localizar e reservar uma sala em até três minutos, sem treinamento. |
| RNF-05 | Disponibilidade | O sistema deverá apresentar disponibilidade mínima de 95% durante o horário letivo. |
| RNF-06 | Compatibilidade | A aplicação web deverá ser compatível com as versões atuais dos navegadores Chrome, Firefox e Edge. |
| RNF-07 | Privacidade | O tratamento dos dados pessoais deverá respeitar a Lei Geral de Proteção de Dados Pessoais (LGPD). |

---

## 6. Regras de Negócio

<div align="justify">

As regras de negócio representam as condições e restrições 
que orientam o funcionamento do sistema, considerando as 
necessidades administrativas e acadêmicas da instituição.

</div>

| Identificador | Regra de negócio |
| --- | --- |
| RN-01 | O acesso às funcionalidades restritas deverá ser realizado por usuários autenticados. |
| RN-02 | O gerenciamento de salas e da grade semestral será de responsabilidade do administrador. |
| RN-03 | Uma mesma sala não poderá possuir duas reservas confirmadas para horários coincidentes. |
| RN-04 | Um docente não poderá ser alocado simultaneamente em salas diferentes. |
| RN-05 | As reservas eventuais deverão respeitar os horários estabelecidos na grade semestral. |
| RN-06 | Toda solicitação de reserva deverá apresentar data, horário, finalidade e quantidade de participantes. |
| RN-07 | As solicitações pendentes deverão ser avaliadas pelo administrador. |
| RN-08 | O cancelamento de uma reserva pelo solicitante deverá estar restrito às suas próprias reservas. |
| RN-09 | Somente salas ativas poderão receber novas reservas. |

---

## 7. Modelagem do Sistema

<div align="justify">

A Linguagem de Modelagem Unificada (UML) foi utilizada como 
instrumento de representação das funcionalidades e dos 
comportamentos previstos para o software.

Os diagramas auxiliam na compreensão dos requisitos, 
permitindo visualizar as interações entre os usuários e 
o sistema, bem como o fluxo de execução de determinadas 
atividades.

</div>

### 7.1 Diagramas de Casos de Uso

Os diagramas de casos de uso apresentam as funcionalidades 
do sistema sob a perspectiva dos atores envolvidos.

#### 7.1.1 Usuário

Representa as funcionalidades gerais relacionadas ao 
acesso e à utilização do sistema.

<div align="center">

<img src="diagramas/casodeuso.png" width="650">

**Figura 1 — Diagrama de casos de uso do usuário.**

</div>

#### 7.1.2 Docente

Representa as interações realizadas pelos professores, 
considerando suas necessidades de consulta e utilização 
dos espaços acadêmicos.

<div align="center">

<img src="diagramas/casodeusos(docente).png" width="650">

**Figura 2 — Diagrama de casos de uso do docente.**

</div>

#### 7.1.3 Discente

Apresenta as funcionalidades destinadas aos estudantes, 
especialmente aquelas relacionadas à consulta de salas 
e à solicitação de espaços para atividades acadêmicas.

<div align="center">

<img src="https://github.com/user-attachments/assets/0d1b3e22-750e-45ff-bb99-53e581ea0ddb" width="650">

**Figura 3 — Diagrama de casos de uso do discente.**

</div>

#### 7.1.4 Coordenador

Apresenta as responsabilidades administrativas relacionadas 
à organização e ao gerenciamento dos ambientes acadêmicos.

<div align="center">

<img src="diagramas/casodeuso(coordenador).png" width="650">

**Figura 4 — Diagrama de casos de uso do coordenador.**

</div>

---

### 7.2 Diagrama de Sequência

O diagrama de sequência representa a ordem temporal das 
interações necessárias para a realização de uma funcionalidade.

Neste projeto, a modelagem apresenta o processo de cadastro 
de usuários, permitindo compreender a comunicação entre 
os elementos envolvidos nessa operação.

<div align="center">

<img src="diagramas/sequencia.png" width="750">

**Figura 5 — Diagrama de sequência do cadastro de usuários.**

</div>

---

### 7.3 Diagrama de Atividades

O diagrama de atividades descreve o fluxo de ações e decisões 
associadas à execução de um processo.

A representação apresentada está relacionada ao procedimento 
de escolha de uma sala de aula, auxiliando na compreensão 
das etapas necessárias para a realização dessa atividade.

<div align="center">

<img src="diagramas/diagramadeatividade.png" width="650">

**Figura 6 — Diagrama de atividades para escolha de sala.**

</div>

---

## 8. Considerações Finais

<div align="justify">

A elaboração deste trabalho permitiu estruturar uma proposta 
de software voltada à organização e ao gerenciamento dos 
espaços físicos de uma instituição de ensino superior.

A identificação dos usuários, a especificação dos requisitos 
funcionais e não funcionais e a definição das regras de negócio 
contribuem para estabelecer uma compreensão mais clara das 
necessidades que deverão ser atendidas pelo sistema.

Além disso, a utilização dos diagramas UML possibilita 
representar as funcionalidades e os processos de maneira 
visual, favorecendo a comunicação e a compreensão da 
solução proposta.

Conclui-se que a aplicação dos conceitos de Engenharia de 
Requisitos constitui uma etapa fundamental para orientar 
o desenvolvimento de um software adequado às necessidades 
da comunidade acadêmica, reduzindo ambiguidades e contribuindo 
para a qualidade do projeto.

</div>

---

## 9. Referências

- Documentação original do Trabalho Prático IV de Engenharia
  de Requisitos. Disponível em:
  [Repositório de referência](https://github.com/Eduardosivla/Engenharia-de-Requisitos-TP4).

- BRASIL. Lei nº 13.709, de 14 de agosto de 2018.
  Lei Geral de Proteção de Dados Pessoais (LGPD).

- Object Management Group (OMG). Unified Modeling Language (UML).
  Disponível em: https://www.omg.org/spec/UML/.

---

<div align="center">

**Universidade Federal do Amazonas — UFAM**  
Instituto de Ciências Exatas e Tecnologia — ICET  
Engenharia de Software — 2026

</div>
