# Eternos

Site da casa de moda masculina Eternos, com ternos, gravatas e esporte fino para o público de Curitiba.

🌐 **Site:** [https://e-ternos.vercel.app/](https://e-ternos.vercel.app/)  
📂 **Repositório:** [github.com/JorgeRamalho/Eternos](https://github.com/JorgeRamalho/Eternos)

## Sobre

A Eternos apresenta uma casa de alfaiataria masculina em Curitiba: ternos sociais, gravatas, esporte fino, camisas e calçados, com quatro lojas (Batel, Juvevê, Água Verde e Centro). O site reúne a coleção, os endereços e o cadastro de conta. O que o diferencia é o trocadilho (E) Ternos: o E em destaque no nome da marca.

## Funcionalidades

- Carrossel de campanha na página inicial, com avanço automático, pausa ao passar o mouse, setas, teclado e gesto de toque
- Coleção permanente com preço e filtro por ternos, esporte fino, gravatas, calçados e camisas
- Fichas das quatro lojas, com endereço, horário e link para o mapa
- Página da marca com o conceito (E) Ternos, os pilares e a linha do tempo em Curitiba
- Cadastro de conta com máscara de telefone e CPF, validação de senha e gravação no navegador
- Menu para telas menores, animação de entrada das seções e inclinação dos cartões

## Tecnologias

- HTML, CSS e JavaScript
- Playwright, nos testes de ponta a ponta

## Como executar

```bash
git clone https://github.com/JorgeRamalho/Eternos.git
cd Eternos
npm install
npm run dev
```

O site abre em `http://localhost:4173`.

Os testes usam o mesmo endereço:

```bash
npm test
```

## Estrutura do projeto

| Pasta ou arquivo | Função |
| --- | --- |
| `index.html` | Página inicial, com o carrossel |
| `colecao.html` | Lookbook com filtros |
| `lojas.html` | Endereços das quatro lojas |
| `sobre.html` | Conceito da marca |
| `cadastro.html` | Formulário de conta |
| `css/style.css` | Estilos do site |
| `js/` | Carrossel, menu e validação do cadastro |
| `assets/` | Imagens da coleção e das lojas |
| `tests/` | Testes com Playwright |

## Autor

**Jorge R. Barbosa**  
💼 LinkedIn: [jorge-ramalho-barbosa-aabb0417b](https://www.linkedin.com/in/jorge-ramalho-barbosa-aabb0417b/)  
👾 GitHub: [JorgeRamalho](https://github.com/JorgeRamalho)  
☎️ Contato: (41) 99143-4153

## Licença

Este projeto está sob a licença MIT.
