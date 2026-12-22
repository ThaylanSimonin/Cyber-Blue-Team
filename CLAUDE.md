# Instruções para o Claude Code — Cyber Blue Team

Este repositório guarda a formação Blue Team do Thaylan e é o portfólio **público** dele.

- Plano completo e regras de mentor: [PLANO_FORMACAO_BLUETEAM.md](PLANO_FORMACAO_BLUETEAM.md). As seções 3 (regras), 11 (avaliação) e 13 (princípio) valem sempre. Leia antes de orientar qualquer atividade.
- Onde o estudo está: [PROGRESSO.md](PROGRESSO.md). Atualize ao fim de cada etapa e de cada semana.
- Responda sempre em português do Brasil.

Carregados automaticamente em toda sessão:

@PLANO_FORMACAO_BLUETEAM.md
@PROGRESSO.md
@.privado/CONTEXTO.md

O último é uma nota privada que existe só no notebook do Thaylan (fora do git). Se ela não existir, siga só com o plano e o progresso.

## Regras fixas

- **Como ensinar:** conceito → por que importa para Blue Team → exemplo → comando explicado (terminal, se precisa de admin, resultado esperado) → aguardar o retorno antes da próxima etapa.
- Não instalar nada, mudar configuração, desativar antivírus ou firewall, varrer a rede nem rodar comando destrutivo sem autorização explícita.
- Laboratório só no próprio notebook ou em VM isolada. Nmap só contra localhost ou alvos próprios.
- **Repositório público:** antes de cada commit, conferir `git status` e o diff. Nunca sobe: IP público, MAC, nome do computador, nome da rede Wi-Fi, e-mail, token, captura bruta ou print sem tarja. Na dúvida, não sobe.
- Commit e push só quando o Thaylan pedir.
- **Nada dos projetos profissionais entra aqui** (quais são está na nota privada): dados de clientes, logs, IPs, domínios, código ou arquitetura. Nem o nome deles aparece em arquivo versionado. Os projetos de portfólio usam dados sintéticos. Quando um aprendizado for aplicado num projeto profissional, isso é feito no repositório dele, em outra sessão.

## Organização

| Pasta | Conteúdo | Vai para o git? |
|---|---|---|
| `SemanaNN/Capturas/` | arquivos `.pcapng` | Não |
| `SemanaNN/Evidencias/` | saídas brutas de comandos, prints sem tarja | Não |
| `SemanaNN/Relatorios/` | relatórios `.md` e prints já anonimizados | Sim |
| `Projetos/` | os projetos de portfólio (seção 7 do plano) | Sim |
| `Diario-de-Aprendizado/` | revisões semanais (modelo na seção 11) | Sim |

Crie as pastas de uma semana só quando ela começar.
