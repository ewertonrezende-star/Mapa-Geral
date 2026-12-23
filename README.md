# Mapa Geral — COOPSINTRA

Aplicação web para apoiar a preparação e o preenchimento dos mapas de stock/encomenda por loja, com base fixa de artigos e fornecedores e análise das vendas recentes.

- **Aplicação:** https://ewertonrezende-star.github.io/Mapa-Geral/
- **Repositório:** https://github.com/ewertonrezende-star/Mapa-Geral
- **Branch de publicação:** `main`
- **Acesso pelo Portal Coop:** módulo Mapa Geral.

## Objetivo

A Central/Compras prepara um mapa e disponibiliza os dados às lojas. Cada loja consulta os artigos relevantes, regista o stock real e as alterações necessárias e guarda o preenchimento online para consolidação pela Central.

## Funcionalidades

### Central / Compras

- Criar um mapa e gerar um código/link de acesso.
- Carregar ficheiros de vendas por loja, incluindo período recente e período homólogo.
- Consultar o estado de preenchimento.
- Partilhar o link com as lojas.
- Acompanhar os dados guardados pelas lojas.

### Lojas

- Aceder ao mapa através do código/link e da credencial da loja.
- Consultar fornecedores e artigos aplicáveis à loja.
- Ver stock do sistema, vendas recentes e vendas do período homólogo.
- Registar stock real e alterações.
- Consultar a previsão e a encomenda final calculadas.
- Guardar o preenchimento online.
- Imprimir, exportar para Excel e enviar os mapas por email, conforme as opções disponíveis na aplicação.

## Lojas abrangidas

| Código | Loja |
| --- | --- |
| AL | Albarraque |
| AM | Arneiro Marinheiro |
| CO | Colares |
| MM | Mem Martins |
| LC | Sintra |
| SA | Sabugo |

## Dados e regras de negócio

- A base de artigos/fornecedores está incorporada na aplicação.
- A apresentação dos artigos considera as vendas recentes da loja.
- O mapa inclui informação do período homólogo quando disponibilizada pela Central.
- O cálculo de previsão considera parâmetros como lead time e cobertura definidos na aplicação.
- Os preenchimentos são guardados online no Supabase.

Os nomes das colunas e a interpretação dos ficheiros de origem devem ser confirmados na interface antes de importar novos formatos do Primavera.

## Instalação (PWA)

A aplicação inclui manifest e service worker e pode ser instalada a partir de um browser compatível. O cache offline não substitui a ligação à internet necessária para sincronizar e guardar os dados.

## Estrutura

- `index.html` — aplicação, interface, regras e catálogo.
- `manifest.webmanifest` — configuração da aplicação instalável.
- `sw.js` — service worker e cache.
- `logo-coopsintra.png` — identidade visual.
- `icons/` — ícones da PWA.

## Desenvolvimento local

Pode servir a pasta através de um servidor HTTP:

```bash
python3 -m http.server 8080
```

Abrir `http://localhost:8080`.

## Segurança e manutenção

- Não colocar passwords, tokens ou chaves privadas no repositório.
- Proteger os dados através das políticas e permissões configuradas no Supabase.
- Não alterar a base de fornecedores, cálculos ou estrutura dos mapas sem validar o impacto nas lojas.
- Preservar os códigos e links dos mapas existentes.
- Testar os perfis Central e Loja antes de publicar.
