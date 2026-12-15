# Respawn

<p align="center"><img src="https://othiagodacruz.github.io/respawn-logo.png" alt="Logo do Respawn" width="180"></p>

> Projeto em construção — esta é a vitrine pública. O código-fonte fica em repositório privado.

## O que é

O Respawn é um aplicativo que transforma a rotina real da pessoa em jogo: ela define a própria meta de atividade física, cumpre na vida real e o avatar dela evolui junto. Não é competição contra os outros — é você contra você mesmo, medido pelo empenho, não pelo desempenho.

Desenvolvido por Thiago Felipe da Cruz, estudante de Análise e Desenvolvimento de Sistemas, como projeto de portfólio e produto.

## Estado atual

- [x] Repositórios criados e organizados
- [x] Definição do produto
- [x] Arquitetura
- [x] Fundação (ambiente rodando)
- [x] Cadastro de usuário com banco de dados
- [x] Login seguro (senha com bcrypt, sessão com token JWT, manter-me conectado e recuperação de senha por e-mail)
- [x] Meta e missão do dia (questionário de dias, missão liberada no dia)
- [x] Lobby e fluxo completo (cadastro, login, questionário, tela inicial)
- [x] Google Agenda (planejamento semanal das missões)
- [x] Logo oficial do aplicativo
- [ ] Primeira versão funcional
- [ ] Publicação

Esta página será atualizada a cada etapa concluída, com telas, tecnologias utilizadas e decisões do projeto.

## Autor

Thiago Felipe da Cruz — Joinville/SC — github.com/othiagodacruz

## Tecnologias

Aplicativo web leve: Python com FastAPI no back-end, HTML/CSS/JavaScript no front-end e SQLite no banco de dados. Avatar 2D em camadas, com evolução visual conforme o empenho da pessoa.

## Cronograma de construção

| Data | Etapa | O que foi feito | Versão | Tempo |
|---|---|---|---|---|
| 12/12/2026 | Definição + Arquitetura + Fundação | Produto definido, arquitetura decidida, ambiente montado e servidor no ar | v0.1 | ~1h |
| 12/12/2026 | Cadastro | Cadastro de usuário com banco de dados, lista de 12 esportes em mix livre e privacidade de peso/altura/IMC | v0.2 | ~1h |
| 14/12/2026 | Login seguro | Login antes da missão, por decisão de arquitetura: senha com bcrypt, sessão com token JWT assinado, chave secreta fora do código, rota protegida, manter-me conectado, recuperação de senha com e-mail real e cadastro no padrão | v0.3 | ~2h |
| 15/12/2026 | Meta e missão do dia | Padrão único para todo esporte: questionário de dias da semana, missão liberada no dia, horário ou livre, detalhe do treino, Google Agenda semanal, lobby e fluxo completo — celular primeiro | v0.4 | ~2h |
| 15/12/2026 | Logo oficial | Identidade visual do aplicativo definida: humano de braços cruzados renascendo em partículas dentro do anel, fundo preto. Logo aplicada no site e nos READMEs; próximo passo: incrementar a logo nas telas existentes, ao lado da escrita Respawn | v0.4 | pausado |

