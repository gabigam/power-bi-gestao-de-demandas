# Medidas DAX

Medidas reconstruídas para o modelo fictício, mantendo os nomes vinculados aos visuais. A grafia incorreta do total foi corrigida.

## Total de Demandas

Uma linha representa uma demanda.

```dax
Total de Demandas = COALESCE(COUNTROWS('Demandas'), 0)
```

## Total de Demandas Cartão

Alias numérico para o cartão.

```dax
Total de Demandas Cartão = [Total de Demandas]
```

## Demandas Executadas

Registros executados no contexto dos filtros.

```dax
Demandas Executadas = COALESCE(CALCULATE([Total de Demandas], KEEPFILTERS('Demandas'[Status] = "EXECUTADA")), 0)
```

## Demandas Executadas Cartão

Alias numérico para o cartão.

```dax
Demandas Executadas Cartão = [Demandas Executadas]
```

## Demandas Pendentes

Demandas pendentes, inclusive as em atraso.

```dax
Demandas Pendentes = COALESCE(CALCULATE([Total de Demandas], KEEPFILTERS('Demandas'[Status] = "PENDENTE")), 0)
```

## Demandas Canceladas

Demandas canceladas.

```dax
Demandas Canceladas = COALESCE(CALCULATE([Total de Demandas], KEEPFILTERS('Demandas'[Status] = "CANCELADA")), 0)
```

## Taxa de Execução

Executadas / total, incluindo canceladas no denominador.

```dax
Taxa de Execução = DIVIDE([Demandas Executadas], [Total de Demandas], 0)
```

## Demandas em Atraso

Pendentes com prazo preenchido e anterior à data atual. É subconjunto de pendentes.

```dax
Demandas em Atraso = COALESCE(CALCULATE([Total de Demandas], KEEPFILTERS('Demandas'[Status] = "PENDENTE"), KEEPFILTERS(NOT ISBLANK('Demandas'[Prazo de execução])), KEEPFILTERS('Demandas'[Prazo de execução] < TODAY())), 0)
```
