# analise-frequencia-cursinho-final
Análise de dados sobre frequência e desempenho dos alunos de um cursinho.
# Análise de Frequência e Desempenho dos Alunos do Cursinho

**Integrante:** Mary Lucia Sampaio Pestana

## 1. Objetivo do projeto

Analisar os dados de frequência e desempenho dos alunos de um cursinho, buscando identificar relações entre faltas, horas de estudo, participação em simulados e notas finais.

## 2. Base de dados

Foi utilizada a base `cursinho_notas.csv`, contendo informações de 368 registros iniciais e 8 variáveis relacionadas aos alunos.

A base foi escolhida por permitir investigar fatores associados ao desempenho acadêmico.

## 3. Perguntas investigadas

- Existe diferença na média de faltas entre os turnos da manhã e da noite?
- Existe relação entre o número de faltas e as notas finais?
- As horas de estudo semanais estão relacionadas às notas?
- Os alunos que participam dos simulados apresentam notas maiores?

## 4. Ferramentas utilizadas

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab

## 5. Principais resultados

- As médias de faltas dos turnos da manhã e da noite foram praticamente iguais.
- Foi identificada uma correlação negativa fraca entre faltas e notas finais (-0,1841).
- Foi identificada uma correlação positiva moderada entre horas de estudo e notas finais (0,5013).
- Os alunos que fizeram simulados tiveram média de 59,36, enquanto os que não fizeram tiveram média de 53,89.
- O teste t de Welch identificou diferença estatisticamente significativa entre as médias dos grupos de participação nos simulados.

## 6. Conclusão

Os resultados indicam que as horas de estudo e a participação em simulados estão associadas a melhores resultados acadêmicos. A análise também mostrou que as médias de faltas foram semelhantes entre os turnos.

O estudo demonstra como a análise de dados pode contribuir para compreender o desempenho dos alunos e apoiar decisões educacionais.
