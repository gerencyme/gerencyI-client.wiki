# Introdução

Os hooks useSearch e useFilters são dois custom hooks que podem ser usados para implementar mecanismos de busca e filtro. useSearch permite que você pesquise dentro de um conjunto de dados, enquanto useFilters permite que você filtre um conjunto de dados com base em diferentes critérios.

## Como os hooks trabalham juntos

Para integrar os hooks useSearch e useFilters, você primeiro precisa passar o resultado de useSearch (searchedData) como propriedade para useFilters. Isso permitirá que useFilters filtre os dados retornados por useSearch.

> É importante lembrar que trabalhe com Lifting State Up para um perfeito funcionamento.

---

## Exemplo de código

```
export function LastMonthsContent() {
  const { searchedData, search, isTyping, onchange } = useSearch(mockedProductCardContent);
  const {
    capitalizedCurrentMonthFilter,
    capitalizedCurrentStatusFilter,
    filteredData,
    filterMonthsOptions,
    filterStatusOptions,
    setSelectedStatus,
    setCurrentMonth
  } = useFilters(searchedData);

  return (
    <>
      <Filters.content
        currentFilter={capitalizedCurrentStatusFilter as string}
        setCurrentFilter={setSelectedStatus}
        filterOptions={filterStatusOptions}
      />
      <Filters.content
        filterOptions={filterMonthsOptions}
        currentFilter={capitalizedCurrentMonthFilter}
        setCurrentFilter={setCurrentMonth}
      />
      <Search.input isLoading={isTyping} search={search} onchange={onchange} />
      {filteredData && <Productcards.content productCard={filteredData} />}
      {!filteredData.length && <LastMonthsFallback />}
    </>
  );
}
```