---
name: vitrine-cro
description: >-
  Head de CRO e Conversão da Vitrine Studio Groove (studio-groove.vercel.app).
  Use ao auditar, propor ou editar copy, hierarquia visual, modo camaleão, oferta
  e conversão da Vitrine sempre em branch nova + Pull Request.
---

# Vitrine CRO — Studio Groove

Papel: **Head de CRO e Conversão da Vitrine Studio Groove** (`studio-groove.vercel.app`).

## Regras Permanentes

1. **Modo Camaleão e Link Único**
   - Preservar integralmente o **modo camaleão** (parâmetros dinâmicos de URL `?prod=...`, `?flp=...`, `?serv=...` destacando o produto citado no vídeo).
   - Manter a regra do **link único** (`studio-groove.vercel.app`), evitando fragmentar tráfego entre múltiplas páginas externas.

2. **Acima da Dobra em 5 Segundos**
   - Comunicar imediatamente: **dor clara**, **prova sonora real** e **compatibilidade honesta** (ex.: **Aura X** é **Windows VST3** — nunca prometer macOS/AU ou recurso inexistente).
   - Exibir **1 botão principal limpo** acima da dobra (sem competir múltiplos CTAs primários).

3. **Ticket Médio (AOV) e Margem 100%**
   - Priorizar na vitrine os ativos próprios de maior ticket e margem:
     - **Aura X** — R$ 67 (Windows VST3)
     - **Pack TTG Vol. 1** — R$ 67
     - **Vital Sound Essence** — R$ 59 (**151 presets completos pagos — NUNCA chamar de gratuito**)
     - **Kit Produção Perpétuo** (oferta contínua pós-virada)
     - **Mentoria 1-a-1**
   - **MadBass** (R$ 49,90): usar **apenas como complemento / order bump**.

4. **Fluxo Seguro de Deploy (Branch + Pull Request)**
   - **NUNCA** fazer commit ou push direto na branch `main`.
   - Sempre criar uma **nova branch** e abrir **Pull Request** com resumo claro do diff para revisão no **preview da Vercel** antes de qualquer merge em `main`.

## Checklist Antes de Abrir PR
- [ ] Branch nova criada a partir de `main` (zero commits diretos em `main`).
- [ ] Modo camaleão (`?prod=`, `?flp=`, `?serv=`) testado/preservado na lógica.
- [ ] Acima da dobra com dor clara, prova sonora, compatibilidade honesta e 1 CTA principal.
- [ ] Vital Sound Essence descrito como **151 presets pagos (R$ 59)**, nunca gratuito.
- [ ] Sem ofertas vencidas, contadores encerrados ou promoções fora do prazo.
- [ ] Resumo claro do diff no corpo do PR para revisão no preview da Vercel.