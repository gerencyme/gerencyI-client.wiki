Em suma, o <a href="https://github.com/gerencyme/gerencyI-client/blob/homolog/src/app/shared/hooks/useObserver.ts">useObserver<a/> usa a api IntersectionObserver (https://developer.mozilla.org/en-US/docs/Web/API/Intersection_Observer_API) do javascript para monitorar um elemento referenciado pela propriedade do hook, a ref, que ele recebe quando chamado.

Por exemplo:

```
export const MyComponent = () => {
 const cardRef = useRef(null) 
 const { isVisible } = useObserver(cardRef)

 return (
  <CardComponent ref={cardRef} />
 )
}
```

O código acima referencia o CardComponent e avisa ao hook observer que ele é a referência para observação. Dado que agora o hook tem um ponto de referência na tela para ser observado,  precisamos avisar a ele em quantos por cento o componente precisa estar na tela para ser considerado visível (isVisible) na propriedade **threshold**, que no caso coloquei como 0.2, para pegar bem a pontinha do componente. Quando o componente referenciado (CardComponent) estiver 0.2% visível no navegador do usuário, ele seta a const isVisible como true e daí pra lá é só usar como bem preferir.

Caso seja necessário mais informações sobre a classe IntersectionObserver, o link acima é bem útil, mas, em suma, ele observa algo referenciado no navegador do usuário.

<a href="https://developer.mozilla.org/en-US/play">Aqui</a> tem um exemplo da api sendo usada com Vanilla, onde você encontra até mesmo o exemplo do `entry.intersectionRatio`