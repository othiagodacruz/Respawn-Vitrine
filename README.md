# Respawn

<p align="center"><img src="https://othiagodacruz.github.io/respawn-logo.png" alt="Logo do Respawn" width="180"></p>

> Projeto em construção — esta é a vitrine pública. O código-fonte fica em repositório privado.

## O que é

O Respawn é um aplicativo que transforma a rotina real da pessoa em jogo: ela define a própria meta de atividade física, cumpre na vida real e o avatar dela evolui junto. Não é competição contra os outros — é você contra você mesmo, medido pelo empenho, não pelo desempenho.

Desenvolvido por Thiago Felipe da Cruz, estudante de Análise e Desenvolvimento de Sistemas, como projeto de portfólio e produto.

## Trailer 1 — pré-lançamento

Teaser de 30 segundos com tudo que foi construído até a v0.45, em formato de reel pra assistir no celular: [respawn-trailer-1.mp4](respawn-trailer-1.mp4)

## Estado atual

**Versão atual: v0.45** · **Tempo total de desenvolvimento até agora: ~9h** (tempo trabalhado, sem contar pausas e noites)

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
- [x] Tema claro/escuro com 6 cores de destaque e logo que acompanha a cor escolhida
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
| 15/12/2026 | Meta, missão do dia e identidade visual | Padrão único para todo esporte: questionário de dias da semana, missão liberada no dia, horário ou livre, detalhe por dia, Google Agenda semanal, lobby redesenhado com experiência e dinheiro, privacidade peso/altura/IMC por lugar e fluxo completo — celular primeiro. Logo oficial definida e aplicada; tema claro/escuro com 6 cores de destaque, logo que acompanha a cor e escolha salva no aparelho e na conta. Versão testada e aprovada | v0.4 | ~3h |
| 15/12/2026 | Entendimento do código | Parada de análise: código revisado e comentado em português nos pontos mais importantes, sem mudar nada, pra o arquiteto entender e aprovar o que foi construído antes de seguir. Trailer 1 de pré-lançamento aprovado e visível acima como preview | v0.45 | ~2h |

