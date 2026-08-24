# Vigia do Radio Connect

Verifica de cinco em cinco minutos se o Radio Connect está no ar. Quando alguma coisa
cai, o GitHub avisa por e-mail.

## Por que este repositório existe separado

**O vigia não pode morar na casa que ele vigia.** Um monitor rodando no mesmo servidor
cala junto no dia em que a máquina cai — que é exatamente o dia em que ele precisava
falar. Este roda na infraestrutura do GitHub.

**E é público de propósito.** Os repositórios do produto são privados, e repositório
privado tem cota de minutos de Actions. Público tem minutos ilimitados, o que permite
checar de cinco em cinco minutos sem custo.

Não há nada aqui além do script de verificação: quatro chamadas a endereços que já estão
abertos na internet, nenhum código do produto, nenhum segredo.

## O que ele verifica

| Endereço | O que responde |
|---|---|
| `api.../saude` | não só se o servidor responde, mas se o **produto** funciona — o agendador vivo, o banco e o Redis de pé |
| `app.` | o aplicativo do ouvinte abre |
| `studio.` | o Studio abre |
| `chat.` | o atendimento abre |

A verificação da saúde é a que importa. Ela devolve 503 quando o agendador para — a falha
mais cara e mais silenciosa do produto, em que a API responde 200 alegremente e o
aplicativo mostra o programa errado por horas.

## Limite conhecido

O agendamento do GitHub atrasa em horário de pico: uma queda pode levar de cinco a quinze
minutos para virar e-mail. É um começo honesto, não um monitor de plantão.

---

TechNow · Radio Connect
