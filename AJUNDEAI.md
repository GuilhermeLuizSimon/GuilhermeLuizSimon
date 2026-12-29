[← Perfil](./README.md)

# Ajundeaí | Quando o cadastro deve pedir CPF?

Uma ONG quer publicar uma vaga de voluntariado. Uma pessoa quer se candidatar a ela. No Ajundeaí, esses dois perfis compartilham parte do cadastro, mas preenchem formulários diferentes.

## Do formulário ao servidor

O formulário de voluntário pede CPF. O de ONG não tem esse campo. Os dois enviam os dados ao mesmo código PHP.

Antes da minha alteração, uma ONG podia receber um erro de CPF sem ter onde preenchê-lo. **Acrescentei uma condição que verifica o tipo de conta antes de chamar a função de CPF.** A mudança preserva a exigência para voluntários e deixa a ONG seguir para as outras verificações.

## Como conferir a regra

Os dois cenários abaixo foram verificados em ambiente local com dados fictícios. Em ambos, os demais campos obrigatórios foram preenchidos.

| Tipo de conta | Entrada | Resultado observado |
| --- | --- | --- |
| Voluntário | CPF ausente | O servidor volta ao formulário, mostra o aviso de CPF e não grava o cadastro. |
| ONG | Sem campo de CPF | O servidor grava a organização e redireciona para o painel. |

A alteração define **quando** verificar o CPF. A função do TCC só confere o comprimento da entrada. Uma próxima melhoria seria normalizar os dígitos, validar o formato e os dígitos verificadores e incluir testes para essas situações.

## Trabalho em equipe

O Ajundeaí foi nosso TCC do ensino médio integrado ao curso técnico em Informática. Criamos o wireframe em conjunto. Também contribuí para o back-end e o banco de dados.

A equipe usou PHP com PDO e MariaDB, além de HTML, CSS e JavaScript. Na busca de vagas, por exemplo, a aplicação combina dados da organização e da oportunidade para mostrar apenas vagas com capacidade disponível.
