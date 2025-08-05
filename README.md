# LojinhaAPIAutomacao
Criando um teste com JUnit


package Modulos.Produto;

import org.junit.jupiter.api.Assertions;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;

@DisplayName("Testes de API REST do Módulo de Produto")
public class ProdutoTest {
    @Test
    @DisplayName("Validar os limites proibidos do valor do Produto")
    public void testValidarLimitesProibidosValorProduto() {
        double valor = 0.01;

        Assertions.assertTrue(valor > 0.00);
    }
}
