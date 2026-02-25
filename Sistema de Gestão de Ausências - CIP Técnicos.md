# Sistema de Gestão de Ausências - CIP Técnicos

Plataforma profissional para gerenciar o calendário de trabalho dos técnicos CIP com precisão e eficiência.

## 🎯 Sobre o Projeto

O **Sistema de Gestão de Ausências CIP** é uma solução completa desenvolvida para gerenciar a disponibilidade de técnicos em tempo real. Com mais de 42 técnicos cadastrados e suporte a 4 setores diferentes, o sistema oferece uma interface intuitiva e profissional para administradores, editores e observadores.

## ✨ Funcionalidades Principais

### 📅 Calendário Inteligente
- Visualize todas as ausências de forma clara e organizada
- Edite diretamente no calendário com interface intuitiva
- Suporte a múltiplos tipos de ausência

### 📊 Análise de Dados
- Estatísticas detalhadas sobre ausências por técnico, setor e tipo
- Exporte relatórios em Excel para análise profunda
- Gráficos e visualizações em tempo real

### 🔐 Acesso Seguro
- Controle granular de permissões (Admin, Editor, Observador)
- Cada usuário vê apenas o que precisa
- Autenticação segura com OAuth integrado

### 👥 Gerenciamento de Setores
- Organize técnicos por setor (B2B, B2C, Melhoria, SC)
- Visualize disponibilidade por setor em tempo real
- Estatísticas agregadas por setor

### 📋 Planilha Profissional
- Visualize programação de trabalho em formato de planilha
- Exporte em Excel com cores codificadas
- Legenda visual clara para cada tipo de ausência

### 🔔 Notificações Automáticas
- Receba notificações quando novas ausências são registradas
- Mantenha-se sempre atualizado sobre mudanças
- Alertas para gestores

## 🎨 Design

O sistema utiliza um design profissional inspirado em plantas arquitetônicas técnicas:

- **Paleta de Cores**: Preto e Laranja (RGB: 255, 107, 53)
- **Tipografia**: Sans-serif em negrito e branca
- **Padrão de Grade**: Sutil e preciso, evocando interface CAD
- **Linhas Técnicas**: Brancas com molduras retangulares

## 👥 Níveis de Acesso

### 🛡️ Administrador
- Acesso total ao sistema
- Gerencia usuários, setores e técnicos
- Pode criar novos usuários e atribuir permissões
- Acesso a todas as funcionalidades

### ✏️ Editor
- Pode editar calendário e registrar ausências
- Acessa dashboard completo
- Pode exportar relatórios
- Sem acesso a gerenciamento de usuários

### 👁️ Observador
- Apenas visualização
- Pode consultar calendário, setores e estatísticas
- Sem permissão para editar ou deletar informações

## 📋 Tipos de Ausências

| Tipo | Código | Cor | Descrição |
|------|--------|-----|-----------|
| Trabalho | T | Verde | Técnico trabalhando normalmente |
| Falta | F | Vermelho | Ausência não justificada |
| Folga | FG | Verde Claro | Dia de descanso programado |
| Doença | D | Laranja | Ausência por motivo de saúde |
| Ausência Programada | AP | Azul | Férias ou licença programada |

## 🏢 Setores Suportados

- **B2B**: Soluções para empresas
- **B2C**: Soluções para consumidores
- **Melhoria**: Projetos de otimização
- **SC**: Suporte ao cliente

## 🛠️ Tecnologia

### Frontend
- React 19 com TypeScript
- Tailwind CSS 4 para design responsivo
- Shadcn/UI para componentes
- Wouter para roteamento

### Backend
- Express.js para servidor
- tRPC para comunicação cliente-servidor
- Drizzle ORM para banco de dados
- MySQL para persistência de dados

### Infraestrutura
- Node.js 22
- Vite para build
- Vitest para testes unitários

## 📊 Estatísticas

- **42+** Técnicos Cadastrados
- **4** Setores Suportados
- **3** Níveis de Acesso
- **5** Tipos de Ausência
- **100%** Responsivo

## 🚀 Como Usar

### Acessar o Sistema

1. Visite a página inicial do sistema
2. Clique em "Acessar Sistema"
3. Faça login com suas credenciais
4. Selecione a funcionalidade desejada

### Gerenciar Ausências

1. Acesse o Dashboard
2. Clique em um dia do calendário
3. Selecione o técnico e tipo de ausência
4. Adicione observações se necessário
5. Confirme a operação

### Exportar Relatórios

1. Acesse o Dashboard
2. Clique em "Exportar Excel"
3. O arquivo será baixado automaticamente
4. Abra em seu programa de planilha favorito

### Gerenciar Usuários (Admin)

1. Acesse a página de Usuários
2. Preencha o formulário de novo usuário
3. Clique em "Gerar Credenciais"
4. Compartilhe as credenciais com o novo usuário
5. O usuário pode fazer login imediatamente

## 📞 Contato

- **Email**: contato@cip.com.br
- **Telefone**: (11) 3000-0000
- **Localização**: São Paulo, SP - Brasil

## 📄 Licença

Este projeto é propriedade da CIP. Todos os direitos reservados.

## 🙏 Agradecimentos

Desenvolvido com foco em precisão, eficiência e facilidade de uso para a equipe de técnicos CIP.

---

**Versão**: 1.0.0  
**Data**: 2026  
**Status**: Em Produção ✅
