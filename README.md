Simulador de Algoritmos de Substituição de Páginas

Um programa em Java que simula e avalia quatro estratégias distintas de gerenciamento de 
memória no computador, analisando qual delas é mais eficiente em evitar travamentos quando a memória está cheia.

Quando a memória do sistema se esgota, ele precisa decidir quais 
dados manter e quais descartar. Existem diversos métodos para fazer essa escolha, algumas inteligentes, 
outras mais simples. O simulador tem como objetivo comparar essas abordagens e identificar qual apresenta o 
melhor desempenho em cenários práticos.

Desenvolvido em Java, um teste que: • Cria uma memória pequena (3 espaços) • Simula programas acessando arquivos
• Compara 4 métodos: • FIFO (o primeiro que entra é o primeiro que sai) • LRU (remove o que não é usado há mais tempo)
• NFU (remove o que foi menos usado até agora) • Ótimo (remove o que será usado mais tarde no futuro)

Execução: • Apenas arquivos java