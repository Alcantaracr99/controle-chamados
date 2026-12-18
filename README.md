# Controle de Chamados

Aplicação web compartilhada para visualizar e editar chamados técnicos.

## Objetivo
- Acesso pelo celular e computador.
- Visualização e edição compartilhadas, com sincronização online.
- Salvamento persistente no banco de dados.
- Exclusão automática dos chamados após 72 horas.
- Campos iniciais: ID do cliente, nome do cliente, telefone, endereço/detalhes, descrição do serviço e status.
- Status previstos: ✅, ❌ e ✅❌.
- Resumo e contagem dos chamados.

## Tecnologias
- Front-end: HTML, CSS e JavaScript.
- Código-fonte: GitHub.
- Hospedagem planejada: GitHub Pages.
- Banco de dados e sincronização: Supabase (PostgreSQL).

## Segurança e configuração
As chaves de acesso do Supabase não devem ser publicadas no repositório. A aplicação usará somente a chave pública/anon do projeto com políticas de acesso (RLS) configuradas no banco. Nunca colocar a chave `service_role` no navegador.

## Próxima etapa
Criar o projeto Supabase para obter a URL do projeto e configurar o banco, as permissões de leitura/edição e a rotina de exclusão automática após 72 horas.
