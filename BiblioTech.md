Projeto para a disciplina de Desenvolvimento de Sistemas I do 2º semestre de Sistemas de Informação - Universidade Presbiteriana Mackenzie.

**Integrantes:**
- Geovanna da Silva Lima - 10420059
- Isabella Sofia Martins - 10420398
- Isadora Caetano Brandão de Sousa - 10420646
- Letícia Santiago da Silva - 10420655

## Sumário
1. [Problema e justificativa](#1-problema-e-justificativa)
2. [Proposta](#2-proposta)
3. [Clientes, usuários e demais envolvidos](#3-clientes-usuários-e-demais-envolvidos)
4. [Critérios de qualidade](#4-critérios-de-qualidade)
5. [Riscos](#5-riscos)
6. [Canvas](#6-canvas)
7. [Diagrama de Caso de Uso](#7-diagrama-de-caso-de-uso)
8. [Diagrama de Classes](#8-diagrama-de-classes)
9. [Diagrama de Sequência](#9-diagrama-de-sequência)
10. [Diagrama de Atividade](#10-diagrama-de-atividade)
11. [Diagrama de Transição de Estado](#11-diagrama-de-transição-de-estado)
12. [Referências](#12-referências)

## 1. Problema e justificativa
Na última década o estado de São Paulo passa por um significativo impasse literário: o desinteresse da população em frequentar livrarias físicas e o fechamento destas.

Conforme o jornal "O Estado de São Paulo" as bibliotecas vem sofrendo com a baixa visibilidade do público brasileiro.
> Em dez anos, a consulta aos livros nas bibliotecas paulistanas caiu 70% – de 2,3 milhões em 2007 para 733 mil em 2016, conforme dados tabulados pelo Estado e obtidos em relatórios do Sistema Municipal de Bibliotecas. A administração municipal espera que, com a mudança no horário e outras melhorias consiga ampliar em até 50% o público das bibliotecas municipais.

Dentre as possíveis problemáticas, cabe afirmar que a falta de tempo para deslocamento até as livrarias, a incerteza de que o leitor irá encontrar o livro desejado e as idas até o estabelecimento para a revalidação do empréstimo são fortes propulsores.

## 2. Proposta
A partir dessa problemática, a BiblioTech é um software comercial que visa tornar a leitura mais acessível para a população de São Paulo, conectando os leitores às bibliotecas mais próximas e tornando um processo simplificado para a renovação e empréstimos de livros.

### 2.1. Encontre a sua biblioteca
Os leitores terão a ferramenta de achar a biblioteca mais próxima da sua localização, possibilitando o acesso simples a uma enorme gama de livros.

### 2.2. Catálogo digital de livros
Os usuários podem explorar vários livros disponíveis nas bibliotecas cadastradas no aplicativo.

### 2.3. Renovação e reserva online
Proporcionamos a facilidade de renovar empréstimos e fazer reservas diretamente pelo aplicativo.

## 3. Clientes, usuários e demais envolvidos
A partir da ideia elaborada temos como cliente, usuário e demais envolvidos:

### 3.1. Clientes:
* Bibliotecas municipais de São Paulo: São os principais clientes da BiblioTech, pois serão os responsáveis por adotar e integrar o software em suas operações.
* Órgãos públicos: As instituições governamentais que gerenciam as bibliotecas municipais, como secretarias de cultura e educação, também são clientes indiretos, pois têm interesse no aumento do acesso à leitura.

### 3.2. Usuários:
* Leitores: São indivíduos que buscam acesso simplificado à leitura, seja para estudo, entretenimento ou pesquisa.
* Funcionários das bibliotecas: São os responsáveis pela administração e operação do sistema, necessitando de treinamento e suporte para utilizar o software.

### 3.3. Demais Envolvidos:
* Comunidade: A população em geral de São Paulo é impactada, pois terá maior acesso à leitura e cultura.
* Autores e editoras: Aumento no acesso aos livros pode implicar em maior divulgação e venda de obras, beneficiando os escritores e as empresas editoriais.
* Desenvolvedores e equipe técnica: São os responsáveis pela criação, manutenção e atualização do software.

## 4. Critérios de qualidade
Alguns critérios observados são:

1. Usabilidade: O software deve ser intuitivo e fácil de usar para os usuários, garantindo uma experiência agradável e eficiente.
2. Confiabilidade: O sistema deve operar de forma consistente e sem falhas, garantindo que os usuários possam acessar as funcionalidades sempre que necessário.
3. Segurança: É fundamental garantir a proteção dos dados pessoais dos usuários, bem como a segurança dos empréstimos realizadas pelo aplicativo.
4. Performance: O software deve ser rápido e responsivo, garantindo tempos de resposta curtos e eficiência no acesso aos recursos.
5. Integração: O produto deve ser capaz de integrar-se facilmente aos sistemas existentes das bibliotecas.

## 5. Riscos
Através de uma análise, identificamos que alguns riscos podem ocorrer, são eles:

1. Resistência: Pode haver resistência por parte das bibliotecas em adotar o novo software devido a questões de mudança organizacional e falta de familiaridade com a tecnologia.
2. Integração complexa: A integração com os sistemas existentes das bibliotecas pode apresentar desafios técnicos e atrasos no desenvolvimento, dificultando a entrega dentro do prazo.
3. Requisitos de usuários não atendidos: Falha na compreensão dos requisitos dos usuários pode levar a um produto final que não atende às expectativas e necessidades do público-alvo.
4. Competição no Mercado: A concorrência de outros produtos similares pode afetar a aceitação e adoção da BiblioTech no mercado, exigindo estratégias de marketing e diferenciação eficazes.

## 6. Canvas
Neste Canvas, visualizamos o esquema do nosso projeto que visa otimizar a interação entre leitores e bibliotecas mediante uma solução baseada em tecnologia comercial, este esquema visual destaca a integração do software com os sistemas existentes das bibliotecas. Ao alinhar as necessidades dos usuários com as capacidades tecnológicas pretendemos tornar as experiências de leitura mais eficientes e acessíveis.

![canvas1329155-1_page-0001](https://github.com/BiblioTech-Mack/Projeto-DS/assets/71272198/f5582876-85cc-4f5e-a3e9-6ba14b20dc6a)

## 7. Diagrama de Caso de Uso
Segundo Guedes (2018), um DCU apresenta uma linguagem de fácil compreensão, fazendo com que todos entendam o funcionamento de um sistema. Além disso, um DCU é utilizado na análise de requisitos e funcionalidades de um sistema, sendo um modelo de orientação em seu desenvolvimento. Posto isto, o seguinte DCU foi construído para auxiliar nesses aspectos.

![DCU](https://github.com/BiblioTech-Mack/Projeto-DS/assets/71272198/1fb7a6d6-7827-4c70-a9ac-5d26bf05fcc8)

### 7.1. Especificação do Caso de Uso
A Especificação do Caso de Uso descreve as interações entre os atores e o sistema, mostrando as funcionalidades específicas que o sistema deve fornecer para atender às necessidades dos usuários. Na BiblioTech desempenha um papel fundamental na definição clara e precisa das operações que serão realizadas pelos usuários através da plataforma. Dessa forma temos as seguintes especificações:

a) Especificação do Caso de Uso - UC01

![image](https://github.com/BiblioTech-Mack/Projeto-DS/assets/71272198/4016f923-55bf-49af-975c-1636fa5681dd)

b) Especificação do Caso de Uso - UC02

![image](https://github.com/BiblioTech-Mack/Projeto-DS/assets/71272198/568f7440-14cc-47ca-a62a-d16c98abca6e)

c) Especificação do Caso de Uso - UC03

![image](https://github.com/BiblioTech-Mack/Projeto-DS/assets/71272198/98f7c11a-a9b4-4fdf-8f8b-55a4c17b298f)

d) Especificação do Caso de Uso - UC04

![image](https://github.com/BiblioTech-Mack/Projeto-DS/assets/71272198/b09a9401-660d-4480-bf7e-abd0959f9d16)

e) Especificação do Caso de Uso - UC05

![image](https://github.com/BiblioTech-Mack/Projeto-DS/assets/71272198/cfd0c4f5-63ca-4562-93b5-c02721a38050)

f) Especificação do Caso de Uso - UC06

![image](https://github.com/BiblioTech-Mack/Projeto-DS/assets/71272198/37da8e69-f881-4b44-999a-0cc31dea2407)

g) Especificação do Caso de Uso - UC07

![image](https://github.com/BiblioTech-Mack/Projeto-DS/assets/71272198/38f7a425-2d5b-4211-8202-926e4df204aa)

h) Especificação do Caso de Uso - UC08

![image](https://github.com/BiblioTech-Mack/Projeto-DS/assets/71272198/a34441be-2978-4276-a8e0-b3dd0234f889)

i) Especificação do Caso de Uso - UC09

![image](https://github.com/BiblioTech-Mack/Projeto-DS/assets/71272198/d282dc83-05b3-496f-b4e6-de42f4e09579)

j) Especificação do Caso de Uso - UC10

![image](https://github.com/BiblioTech-Mack/Projeto-DS/assets/71272198/001a3fba-9d7b-4fee-bb41-830c48fcf833)

k) Especificação do Caso de Uso - UC11

![image](https://github.com/BiblioTech-Mack/Projeto-DS/assets/71272198/5d6e0cb6-a7e4-49af-8bb0-7e760215dfe2)

![image](https://github.com/BiblioTech-Mack/Projeto-DS/assets/71272198/19e3e3cc-8ea0-4981-b277-9a66ab6f6195)

l) Especificação do Caso de Uso - UC12

![image](https://github.com/BiblioTech-Mack/Projeto-DS/assets/71272198/fed65679-7a28-4352-be3f-d716af99b53e)

![image](https://github.com/BiblioTech-Mack/Projeto-DS/assets/71272198/0192eea4-271f-49f7-92c2-475953961faf)

## 8. Diagrama de Classes
De acordo com Martin (2003), um Diagrama de Classes representa os tipos (classes) de objetos de um sistema, trazendo as propriedades, funcionalidades e relacionamentos dos objetos, representa visualmente o código do sistema. Dessa forma, o Diagrama de Classes foi construído pensado no projeto BiblioTech.

![DC](https://github.com/BiblioTech-Mack/Projeto-DS/assets/71272198/d1c828dd-315c-46ea-a0f1-24e68c9761e1)

## 9. Diagrama de Sequência
Os diagramas de sequência, trazem elementos essenciais de representações visuais das interações entre objetos para o desenvolvimento de sistemas orientados a objetos, facilitando a modelagem e entendimento do comportamento dinâmico do sistema de software (GUEDES, 2018). A partir desse princípio, o seguinte diagrama foi criado.

![ds_page-0001](https://github.com/BiblioTech-Mack/Projeto-DS/assets/71272198/b2d26f71-0303-4053-a470-6191ed834a71)

## 10. Diagrama de Atividade
Os Diagramas de Atividade oferecem uma representação visual poderosa para modelar o fluxo de controle em sistemas de software, proporcionando aos designers e desenvolvedores uma compreensão clara e abrangente das interações entre usuários e sistemas (CONTE, 2018; SILVA, 2018; VALENTIM, 2018). Nesse capítulo, analisamos as diretrizes de usabilidade do projeto BiblioTech para a criação do Diagrama de Atividade.

![DCU (2)](https://github.com/BiblioTech-Mack/Projeto-DS/assets/71272198/caec30ba-684c-42c2-8f02-849557233d71)

## 11. Diagrama de Transição de Estado
Segundo Gilleanes (2018), um Diagrama de Transição de Estado oferece uma representação visual que modela o comportamento dinâmico de sistemas que mudam de estado ao longo do tempo. Ao explorar o projeto BiblioTech e os conceitos fundamentais projetamos o seguinte diagrama, agregando valor tanto à análise quanto ao desenvolvimento do sistema.

![Diagrama de Transição de Estados (1)](https://github.com/BiblioTech-Mack/Projeto-DS/assets/71272198/dcef7def-efc2-4c45-a87e-5320d0878347)

## 12. Referências
FOWLER, Martin. 2003. **UML Distilled: A Brief Guide to the Standard Object Modeling Language**. 3rd ed. Addison-Wesley Professional.

GUEDES, Gilleanes Thorwald Araujo. **UML 2 - Uma Abordagem Prática**. São Paulo, SP, Brasil: Novatec Editora Ltda., 2018.

SILVA, Williamson; COSTA VALENTIM, Natasha M.; CONTE, Tayana. Projetando diagramas de atividade visando a usabilidade de aplicações interativas. In: Proceedings of the 13th Brazilian Symposium on Human Factors in Computing Systems. 2014. p. 349-352.

