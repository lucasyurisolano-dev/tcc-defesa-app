# TCC Defesa App

Aplicação web estática para auxiliar a preparação e o controle de tempo de apresentações acadêmicas.

## Recursos

- **Cronômetro:** tempo total e por bloco, indicadores de progresso, navegação, pausa, reinício e alertas visuais e de vibração.
- **Simulador:** treino por blocos, roteiro, banco de perguntas, sorteio, avaliação e acompanhamento de desempenho.
- **Registro de treino:** histórico e estatísticas locais, importação e exportação de backup.
- **Recursos opcionais do navegador:** gravação e reconhecimento de voz, vibração, tela cheia e manutenção da tela ativa. A disponibilidade varia conforme navegador, dispositivo e permissões.

## Como executar

Não é necessário instalar dependências da aplicação. Na raiz do repositório, abra `index.html` no navegador. Para servir os arquivos localmente, execute:

```bash
python -m http.server 8000
```

Acesse `http://localhost:8000/`. Para recursos de microfone, use um contexto seguro (localhost ou HTTPS) e autorize a permissão quando necessário.

## Estrutura

```text
index.html             # Página inicial
cronometro/index.html  # Controle de tempo
teste/index.html       # Simulador de treino
```

**Tecnologias:** HTML, CSS e JavaScript. Os registros de treino utilizam armazenamento local do navegador; exporte um backup antes de limpar os dados. Recursos externos e APIs do navegador podem exigir conexão ou permissões.

## Teste manual

Abra as duas páginas, verifique os controles de tempo e navegação, registre uma sessão de teste e confira a persistência e o fluxo de exportação/importação. Teste os recursos de voz e alertas no dispositivo pretendido.

## Contribuições

Melhorias e relatos de problemas são bem-vindos. Prefira alterações pequenas, descreva o que mudou e indique os passos usados para conferir o comportamento.
