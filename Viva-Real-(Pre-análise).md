## Viva Real

* Link do portal:https://www.vivareal.com.br/

##### Autenticação e Segurança
- [ ] Tem captcha
- [ ] Necessita de captcha a cada consulta  
- [ ] Necessita de captcha a cada página

##### Sessão e Cookies
- [ ] Existe?
- [ ] Cookies são obrigatórios (JSESSIONID)
- [ ] Tem tempo limite de sessão
- [ ] Busca serial (Duas requisições diferentes que trazem o mesmo resultado)
- [ ] Tem limite de requisições por sessão ou por IP

##### Navegação, estrutura e Javascript
- [ ] Utiliza Javascript para a exibição de elementos
- [ ] Utiliza Javascript para o carregamento de páginas  
- [ ] Utiliza IFrame
- [ ] Tem PopUps
- [x] Possui paginação

##### Filtros de pesquisa
- [x] Cidade
- [x] Tipo do imóvel
- [x] Preço máximo
- [x] Preço mínimo
- [x] Número de quartos

###### Observações:

##### Consulta

 A url é gerada da seguinte forma:
  1 - consulta (venda, alugel, imoveis-lancamentos)
  2 - estado
  3 - cidade
  4 - residencia (apartamento_residencial, casa, flat e etc)

Ex: https://www.vivareal.com.br/venda/pernambuco/recife/apartamento_residencial/

##### Extração
- Estrutura do HTML
  - [ ] Hard :new_moon_with_face: (Só regex)
  - [ ] Medium :first_quarter_moon: (Tabelas mal estruturadas)
  - [x] Easy :full_moon: (Só Json ou Tabelas bem estruturadas)


###### Observações:

##### Particularidades do portal

- [Descreva particularidades gerais da portal]