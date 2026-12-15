# Respawn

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
- [ ] Meta e missão do dia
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

## Versões

O Respawn é versionado como produto de verdade: cada entrega que funciona vira uma versão, e as melhorias entram como atualizações.

| Versão | O que entrou |
|---|---|
| v0.1 | Fundação: servidor no ar e primeira tela |
| v0.2 | Cadastro de usuário com banco de dados, lista de esportes e privacidade de peso/altura |
| v0.3 | Login seguro: bcrypt, token JWT, chave fora do código, rota protegida, manter-me conectado, recuperação de senha por e-mail e cadastro no padrão |
