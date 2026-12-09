# Projeto Integrador em Ciência de Dados III: sistema especialista para infraestrutura escolar

Sistema especialista em Python que diagnostica problemas de energia, internet e equipamentos em escolas, a partir de respostas sobre a infraestrutura. Usa uma base de conhecimento com regras SE-ENTÃO e um mecanismo de inferência, como nos sistemas especialistas estudados na disciplina de Introdução à IA.

## Problema

Quando uma escola perde conexão ou um equipamento para de funcionar, a equipe nem sempre sabe por onde começar. Um sistema baseado em regras pode orientar o diagnóstico a partir de perguntas simples e explicar cada conclusão.

## Como funciona

- **Base de conhecimento:** regras no formato SE condição(ões) ENTÃO conclusão, criadas a partir de exemplos de diagnóstico.
- **Mecanismo de inferência:** encadeamento para frente. Os fatos informados pelo usuário disparam regras, até chegar a uma conclusão.
- **Explicação:** o sistema informa quais regras e fatos levaram à conclusão.

Exemplo de regra:

```
SE   a escola não tem energia da rede pública
E    não há gerador
ENTÃO verificar fornecimento de energia e registrar a ocorrência
```

## Relação com o Censo Escolar

As variáveis de infraestrutura do Censo Escolar (INEP) inspiram as perguntas e os fatos do sistema, como energia da rede pública, energia renovável, internet e banda larga e quantidade de computadores. O sistema não usa dados individuais de escolas para diagnóstico. As regras são exemplos didáticos.

## Escopo

- Base de conhecimento com regras de energia, internet e equipamentos.
- Mecanismo de inferência com encadeamento para frente.
- Explicação da conclusão.
- Testes para as regras principais.

## Como executar

```bash
git clone https://github.com/tatianefranco/projeto-integrador-ciencia-dados-III-sistema-especialista.git
cd projeto-integrador-ciencia-dados-III-sistema-especialista
python -m pytest tests/
```

## Estrutura

```
├── README.md
├── requirements.txt   (sem dependências externas)
├── src/       base de conhecimento e mecanismo de inferência
├── tests/     testes das regras e da inferência
├── docs/      descrição das regras e exemplos de diagnóstico
└── imagens/   diagramas, se houver
```

## Tecnologias

Python (biblioteca padrão).

## Status

Em desenvolvimento.
