# AGENTS.md — Pedro Iff (GitHub Profile README)

> Diretrizes e regras operacionais para Agentes de IA no repositório especial de perfil `pedroiff0`.

---

## 1. Visão Geral
- **Repositório:** `pedroiff0/pedroiff0` (`~/Repositorios/01-projetos/pessoal/pedroiff0`).
- **Propósito:** Página de apresentação pública do perfil GitHub de Pedro Iff (`README.md`), badges de tecnologias, estatísticas e animação do gráfico de contribuições (Snake SVG).

---

## 2. Regras Operacionais para Agentes
1. **Design e Visual:**
   - Preservar alinhamentos visuais, SVGs e badges em markdown / HTML renderizado pelo GitHub.
2. **Automações de Métricas:**
   - O workflow `snake.yml` executa diariamente para atualizar os gráficos em `output`.
3. **CI/CD:**
   - Workflows rápidos de validação com timeout de 5 minutos (`timeout-minutes: 5`).
