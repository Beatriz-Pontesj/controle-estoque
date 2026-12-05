| Entrada | Esperado | Obtido | Resultado |
|---|---|---|---|
| podeAtenderPedido(10, 4) | true | true | PASSOU |
| podeAtenderPedido(3, 4) | false | false | PASSOU |
| podeAtenderPedido("10", 4) | "Quantidade inválida" | "Quantidade inválida" | PASSOU |
| estoqueAposVenda(3, 4) | "Estoque insuficiente" | "Estoque insuficiente" | PASSOU |
| estoqueAposVenda(5, 4) | "Estoque mínimo atingido" | "Estoque mínimo atingido" | PASSOU |
| estoqueAposVenda(5, 3) | 2 | 2 | PASSOU |
| podeAtenderPedido(5, 5) | true | true | PASSOU |