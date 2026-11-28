# Validação do ERGO — 28/11/2026

Este documento consolida os resultados da validação da base evoluída de desenvolvimento do ERGO. A primeira versão destinada ao ambiente de produção encontra-se em processo de homologação.

## Testes automatizados

Comando executado no ambiente Windows local:

    python manage.py test tasks upgrades --settings=ergo.test_settings -v 2

Resultados:

- 16/11/2026: 43 testes aprovados.
- 17/11/2026: 48 testes aprovados.
- 26/11/2026: 49 testes aprovados.
- Resultado após integração das alterações: Ran 49 tests in 2.076s / OK.
- Banco de testes: SQLite em memória.
- Commit validado em 26/11/2026: `9f3b1f3`.
- 28/11/2026: 50 testes aprovados na base integrada.
- Resultado final: Ran 50 tests in 0.910s / OK.
- Commit final validado: `017edaa`.

## Verificações funcionais realizadas

- Atribuições independentes por executor e controle de acesso por papel.
- Associação visual entre cada executor e seu respectivo status.
- Checklist ergonômico individual.
- Comentários e anexos protegidos.
- Autoavaliação e avaliação do interessado.
- Devolução para ajustes, reexecução e aprovação final.
- Preservação do histórico de avaliações por ciclo.
- Modelos reutilizáveis e cópia dos checklists.
- Geração recorrente e idempotência no cenário mensal testado.
- Listagem de tarefas sem duplicidade.
- Identificação de tarefas sem executor atribuído.
- Bloqueio de alterações após aprovação.
- Restrição de acesso às rotas internas e aos anexos, com resposta HTTP 403.

## Integração do código

Em 26/11/2026, foram integradas a melhoria da listagem por executor, seu teste de regressão e a correção remota da migração 0009 de usuários e permissões.

Após a integração, os 49 testes automatizados foram novamente aprovados e o código consolidado foi enviado ao GitHub.

## Consolidação de 28/11/2026

As correções analíticas do commit `46eb425` foram integradas
às alterações remotas no commit `017edaa`.

A suíte compartilhada foi executada em SQLite temporário,
com 50 testes aprovados, incluindo a regressão do histograma.
A validação não utilizou o banco MySQL operacional.

## Comparação com a base original

A base de referência ERGO_v1.zip já continha registros ABC,
avaliações, dashboard estatístico, exportações CSV
e geração de PDF pelo navegador.

A evolução analítica acrescenta e amplia indicadores,
visualizações, recomendações por regras, consultas JSON,
checklist preventivo, divergências entre avaliações,
sugestões administrativas, relatório PDF no servidor
e exportação CSV pseudonimizada.

A comparação demonstra diferenças funcionais entre as bases,
mas não comprova isoladamente a autoria individual de cada
implementação.

A integração com equipamentos externos e a validação
com sensores físicos não fazem parte do escopo do TCC analítico.

## Limitações da validação

Os resultados demonstram o comportamento dos cenários avaliados, mas não constituem certificação de segurança, validação científica do instrumento, teste de carga ou homologação em produção.

A compatibilidade da última correção de migração com o banco MySQL operacional ainda requer verificação específica.

## Distribuição do código

A disponibilização pública do repositório deverá ser alinhada com os responsáveis pelo projeto, preservando a autoria e os créditos do desenvolvimento original.