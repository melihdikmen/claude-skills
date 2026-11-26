# claude-skills

Claude (claude.ai / Claude Code) için yazdığım skill'ler.

## Skill'ler

| Skill | Ne yapar |
|---|---|
| [`fde-proje-plani`](skills/fde-proje-plani/SKILL.md) | Yeni bir AI projesine Forward Deployed Engineer gibi başlamak için: önce en fazla 10 soru sorup ihtiyacı netleştirir, sonra 16 başlıklı bir FDE kontrol listesine göre (problem ve metrik, RICE, baseline, mimari, context layer, model seçimi, eval, otonomi/HITL, güvenlik, güvenilirlik, gözlemlenebilirlik, deployment/AgentCore, sorumlu AI, devir, fazlar, açık sorular) `PROCESS.md` planı yazar. |

## Kullanım

- **claude.ai:** Skill klasörünü zip'leyip *Settings → Capabilities → Skills* bölümünden yükleyin.
- **Claude Code:** Klasörü `~/.claude/skills/` (kişisel) veya projede `.claude/skills/` altına kopyalayın.

Ardından sohbette `/fde-proje-plani` yazarak ya da "yeni bir AI projesine başlıyorum" diyerek tetikleyebilirsiniz.

## Arka plan

`fde-proje-plani`, Ed Donner'ın *AI FDE: The Forward Deployed Engineer & Agentic AI Architect* kursundan aldığım notlardan ve kendi projelerimden çıkardığım kontrol listesine dayanıyor.
