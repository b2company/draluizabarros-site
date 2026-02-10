# Dra. Luiza Barros - Site

Site institucional criado com Framer, exportado para HTML estático para deploy no GitHub Pages e Vercel.

## Deploy

### GitHub Pages

1. Faça push do repositório para o GitHub
2. Vá em Settings > Pages
3. Selecione a branch `main` e pasta `/` (root)
4. Salve e aguarde o deploy

### Vercel

1. Importe o repositório no Vercel
2. Configure:
   - Framework Preset: `Other`
   - Root Directory: `./`
   - Build Command: (deixe vazio)
   - Output Directory: `./`
3. Deploy

## Estrutura

```
.
├── index.html          # Página principal (arquivo único com tudo inline)
├── README.md           # Este arquivo
└── vercel.json         # Configuração Vercel (opcional)
```

## Domínio Original

Este site é uma cópia estática de: https://draluizabarros.com.br/

## Tecnologia

- Framer (exportado via SingleFile)
- HTML/CSS/JS inline
- Sem dependências externas
