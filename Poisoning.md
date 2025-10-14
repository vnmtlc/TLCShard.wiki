# 🧪 Sistema de Poison de Armas – Documentação Oficial (TLC Shard)

## 📘 Introdução
O sistema de **Poison** aplicado através de armas foi atualizado no **TLC Shard** para aprimorar o equilíbrio entre sorte e habilidade, tornando o uso da skill **Poisoning** mais relevante durante os combates.

## 🔄 Novo Funcionamento

A partir desta atualização, o sistema passa a seguir a nova lógica abaixo:

- O poison pode ser aplicado **a partir da 4ª porrada**.
- As chances de aplicar poison são agora baseadas em **probabilidades fixas e acumulativas**:
  - *Deadly Poison:* **1 em 12** de chance de aplicar (≈ 8,3%)
  - *Greater Poison:* **1 em 9** de chance de aplicar (≈ 11,1%)

> 💡 O poison será aplicado **por sorte** ou **garantidamente** caso o número de porradas alcance o limite definido pela chance.
> 
> Exemplo: *Deadly Poison* será **garantido** até a **12ª porrada** se não tiver sido aplicado antes.

---

## 🧬 Escalonamento por Habilidade (Skill Bonus)

A skill **Poisoning** agora influencia diretamente nas chances de sucesso ao aplicar o veneno.

- Cada ponto acima de **100.0** em *Poisoning* concede **+1%** de chance adicional.
- Assim, um jogador com **120.0 de Poisoning** possui:
  - **+20%** de chance adicional de aplicar o poison.

### 🧮 Exemplo prático:
| Tipo de Poison | Chance base | Bonus com 120.0 | Chance total |
|----------------|--------------|------------------|---------------|
| Deadly Poison  | 1 em 12 (~8,3%) | +20% | ~10% efetivo |
| Greater Poison | 1 em 9 (~11,1%) | +20% | ~13,3% efetivo |

> 🧠 Isso significa que jogadores altamente treinados em *Poisoning* serão significativamente mais eficientes ao envenenar seus inimigos.