Welcome to the taskList wiki!

package br.com.itau.gg.core.model;

import br.com.itau.gg.utils.PojoTest;
import org.junit.jupiter.api.BeforeAll;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.springframework.test.context.junit.jupiter.SpringExtension;


import java.io.IOException;
import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;

@ExtendWith(SpringExtension.class)
public class ModelTests extends PojoTest {
    //TODO TESTAR USANDO A CLASSE Garantia como NON_TESTED
    static List<Class> NON_TESTED = Arrays.asList(Garantia.class);

    @BeforeAll
    public static void setupTest() throws IOException, ClassNotFoundException {
        PojoTest.setup("br.com.itau.gg.core.model");
    }
    @Test
    public void shouldBeWellImplementedTest() {
        super.shouldBeWellImplementedTest();
    }

}

