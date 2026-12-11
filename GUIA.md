# Meu Consultório — guia de instalação (para você, não para ela)

## 1. Antes de ela criar a conta (uma vez só, ~1 minuto)
No painel do Supabase → projeto **consultorio-psi** → Authentication → Sign In / Providers → Email:
desligue **"Confirm email"** e salve.
(Sem isso, o e-mail de confirmação não chega para ela: o envio gratuito do Supabase só manda e-mail para membros da sua organização.)

## 2. Criar as duas contas
Abram o endereço do app → "Primeiro acesso? Criar minha conta":
- **Você** escolhe **Administrador**: vê se o sistema está funcionando, o espaço usado, e pode criar uma senha nova para ela. **Não vê pacientes nem prontuários** (sigilo profissional).
- **Sua esposa** escolhe **Psicóloga**: só ela vê e escreve os dados dos pacientes.

O sistema aceita no máximo essas 2 contas, uma de cada tipo. Depois disso, ninguém mais consegue se cadastrar. **Não criem contas de teste.**

## 3. Como os dados ficam protegidos
- Tudo fica no banco Supabase (São Paulo), não no navegador.
- Nada pode ser apagado: o banco recusa exclusões. "Arquivar" só esconde o paciente da lista.
- Toda edição de evolução guarda a versão anterior com data e hora.
- Salvamento automático; se a internet cair, as alterações ficam guardadas no aparelho e são enviadas quando voltar.
- O sistema bloqueia sozinho após 30 minutos sem uso.

## 4. Armazenamento e segurança a longo prazo
- Plano gratuito: 500 MB. Texto ocupa muito pouco — dá para dezenas de milhares de evoluções (muitos anos de consultório).
- Pontos fracos do plano gratuito: **não tem backup automático** e o projeto **pausa após 7 dias sem uso** (os dados não somem, mas é preciso reativar no painel).
- Recomendado para dados clínicos: **plano Pro (US$ 25/mês)** — backups diários automáticos, sem pausa, 8 GB.
- Em qualquer plano: ela deve usar **Menu → Fazer backup** toda semana e guardar o arquivo em local seguro. O app lembra quando passar de 7 dias.

## 5. Se ela esquecer a senha
Entre com a sua conta de administrador → "Criar nova senha para a psicóloga" → passe a senha para ela pessoalmente. Nenhum dado é perdido. Ela pode trocar depois em Menu → Trocar senha.

## 6. Segurança da sua conta no Supabase
Quem entra na sua conta do Supabase consegue ver o banco pelo painel. Ative a verificação em duas etapas (Account → Security) e use uma senha forte.
