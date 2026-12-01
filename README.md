# Acomoda UFLA 🏠🎓

> Plataforma web de moradia estudantil transparente para a comunidade universitária de Lavras/MG.  
> Trabalho Prático Incremental da disciplina **Empreendedorismo em Sistemas de Informação (2026/2)** — DCC/UFLA.

- **Aplicação em produção (MVP):** [https://ez1309.github.io/empreendedorismo/](https://ez1309.github.io/empreendedorismo/)
- **Apresentação final em vídeo (YouTube):** [https://youtu.be/E4nFfoEcATo](https://youtu.be/E4nFfoEcATo)
- **Relatório Final (PDF):** [`docs/relatorio-final/relatorio-final-acomoda-ufla.pdf`](docs/relatorio-final/relatorio-final-acomoda-ufla.pdf)
- **Slides do Pitch (PDF):** [`docs/apresentacao/pitch-acomoda-ufla.pdf`](docs/apresentacao/pitch-acomoda-ufla.pdf)
- **Situação atual do projeto:** Concluído (Entregas 1 a 5, MVP funcional hospedado, Relatório Final em PDF e Vídeo Pitch publicados).

---

## 🎯 Problema, Público-Alvo e Proposta de Valor

- **Problema:** A busca por moradia compartilhada em Lavras (repúblicas, apartamentos divididos, kitnets e pensionatos) é fragmentada entre grupos de WhatsApp, redes sociais e anúncios sem padrão. Isso gera assimetria de informações: **100% dos buscadores entrevistados** na validação relataram falta de clareza sobre o custo mensal real (*"contas invisíveis"* como condomínio, água, energia, internet e limpeza) e **85,7%** já desistiram ou mudaram de casa por incompatibilidade de convivência.
- **Público-alvo:** Estudantes da UFLA (especialmente migrantes — 7.207 de 9.258 discentes ativos) que procuram vaga em moradia compartilhada, além de moradores/ofertantes que precisam repassar quartos vagos e comércios locais do entorno do campus (anunciantes B2B no modelo de receita).
- **Proposta de valor:** Centralizar vagas em um formato padronizado com **transparência total de custos** (aluguel base + despesas detalhadas = total mensal fechado), **regras explícitas de convivência (*fit* cultural)** e **contato direto via WhatsApp** em um clique.

---

## 💻 Descrição do MVP e Tecnologias Utilizadas

O MVP implementa de ponta a ponta o fluxo principal **acesso → busca/filtros/ordenação → detalhamento de custos abertos → contato direto via WhatsApp**, utilizando uma base estruturada de 10 imóveis realistas de Lavras (`vagas_mock.json`), suporte a **Modo Claro (identidade UFLA)** e **Modo Escuro**, alternância entre **Grid e Lista** e abertura de detalhes em nova aba (`?vaga=ID`).

- **Frontend:** React 19, Vite 8, Tailwind CSS 3, Lucide React
- **Deploy / CI-CD:** GitHub Actions (`.github/workflows/deploy.yml`) + GitHub Pages
- **Licença:** MIT ([`LICENSE`](LICENSE))

---

## 🚀 Como Executar Localmente

### Pré-requisitos
- [Node.js](https://nodejs.org/) v18+ e `npm`
- `git`

### Passo a passo
```bash
# 1. Clonar o repositório
git clone https://github.com/Ez1309/empreendedorismo.git
cd empreendedorismo

# 2. Acessar a pasta do frontend e instalar dependências
cd frontend
npm install

# 3. Iniciar servidor de desenvolvimento
npm run dev
```
Acesse localmente em: `http://localhost:5173`.  
Para gerar a compilação de produção: `npm run build`.

---

## 📁 Organização do Repositório

```text
empreendedorismo/
├── docs/
│   ├── entrega-01/          # Descoberta do problema e oportunidade
│   ├── entrega-02/          # Validação do problema, clientes e concorrentes
│   ├── entrega-03/          # Proposta de valor, BMC, PBMC, escopo MVP e wireframes
│   ├── entrega-04/          # MVP funcional, arquitetura, prints e validação
│   ├── entrega-05/          # Viabilidade, formalização simulada, LGPD, PI e apêndices
│   ├── relatorio-final/     # Relatório Final consolidado (PDF)
│   └── apresentacao/        # Slides e material do Pitch final
├── evidencias/              # Evidências secundárias, gráficos das pesquisas, SVGs e prints
└── frontend/                # Código-fonte do MVP (React + Vite + Tailwind CSS)
```

---

## 👥 Integrantes

| Integrante | GitHub |
|---|---|
| Ezequiel Dominguez Santos | [@Ez1309](https://github.com/Ez1309) |
| Lucas Emanuel Neves de Sousa | [@lucasensousa](https://github.com/lucasensousa) |
| Nicolas Matheus Lima Oliveira | [@nicolas-mtheus](https://github.com/nicolas-mtheus) |
| Anthony Jose da Silva | [@AnthonyJSilva03](https://github.com/AnthonyJSilva03) |
