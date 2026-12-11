# Dra. Amanda Polycarpo – Prontuário — guia de instalação (para você, não para ela)

## 1. Antes de criar os usuários (uma vez só, ~1 minuto)
No painel do Supabase → projeto **consultorio-psi** → Authentication → Sign In / Providers → Email:
desligue **"Confirm email"** e salve.
O login é por **usuário e senha**, sem e-mail. Por dentro, o sistema guarda um endereço interno (ex.: `amanda@usuarios.invalid`) que nunca recebe mensagens; por isso a confirmação por e-mail precisa estar desligada.

## 2. Criar os dois usuários
Abram o endereço do app → "Primeiro acesso? Criar meu usuário":
- **Você** escolhe **Administrador**: vê se o sistema está funcionando, o espaço usado, e pode criar uma senha nova para ela. **Não vê pacientes nem prontuários** (sigilo profissional).
- **Sua esposa** escolhe **Psicóloga**: só ela vê e escreve os dados dos pacientes.

O sistema aceita no máximo esses 2 usuários, um de cada tipo. Depois disso, ninguém mais consegue se cadastrar. **Não criem usuários de teste.**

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

## Pagamentos
- **Psicóloga:** cada sessão mostra "Pagamento pendente" ou "Pago". O botão "Marcar como pago" pergunta a forma (Pix, dinheiro, cartão, transferência) e a data. O valor vem do campo "Valor da sessão" do paciente e pode ser alterado por sessão. A tela **💰 Financeiro** mostra o mês: recebido, a receber e o total em aberto.
- **Administrador:** no painel, o cartão **Financeiro** mostra o mesmo resumo, com os pacientes só pelas **iniciais** (sigilo).
- Toda mudança de pagamento fica registrada para sempre e vai junto no backup.

## Demonstração
No painel do administrador há o botão **"Abrir demonstração"**: mostra o sistema como a psicóloga vê, com pacientes fictícios. Nada é salvo.

## Aumentar o armazenamento
No painel do administrador, cartão **Armazenamento**: a barra fica laranja aos 70% e vermelha aos 90%, e a psicóloga também recebe um aviso a partir de 85%.
O botão **"Aumentar armazenamento"** abre a página de planos do Supabase. Mude para **Pro** e depois marque "Pro (8 GB)" no painel. Os dados não mudam de lugar.
Se o espaço encher, o banco passa a só permitir leitura: nada é perdido.

## 5. Se alguém esquecer a senha
- **Ela:** você entra com o usuário de administrador → "Criar nova senha para a psicóloga" → passe a senha para ela pessoalmente. Nenhum dado é perdido. Ela pode trocar depois em Menu → Trocar senha.
- **Você:** no painel do Supabase → Authentication → Users → seu usuário → redefinir senha (ou peça ajuda ao Claude).

## 6. Segurança da sua conta no Supabase
Quem entra na sua conta do Supabase consegue ver o banco pelo painel. Ative a verificação em duas etapas (Account → Security) e use uma senha forte.
