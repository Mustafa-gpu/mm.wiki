import static org.junit.Assert.*;
import static org.mockito.Mockito.*;

import org.junit.Before;
import org.junit.Test;

public class CoffeeMakerTest {

    private CoffeeMaker coffeeMaker;
    private RecipeBook recipeBook;

    @Before
    public void setUp() {
        // Create a mock/stubbed RecipeBook
        recipeBook = mock(RecipeBook.class);
        
        // Inject the stubbed RecipeBook into the CoffeeMaker
        coffeeMaker = new CoffeeMaker(recipeBook); // Assuming CoffeeMaker takes RecipeBook in constructor
    }

    @Test
    public void testPurchaseBeverage() {
        // Arrange: Set up a selected recipe and mock its ingredients and price
        Recipe selectedRecipe = new Recipe();
        selectedRecipe.setName("Latte");
        selectedRecipe.setAmtChocolate(2);
        selectedRecipe.setAmtCoffee(3);
        selectedRecipe.setAmtMilk(1);
        selectedRecipe.setPrice(250); // Assuming 250 cents
        
        // Stub the RecipeBook to return the selected recipe
        when(recipeBook.getRecipe(1)).thenReturn(selectedRecipe); // Assuming recipe number 1 is for Latte
        
        // Act: Simulate the user selecting and purchasing the beverage
        coffeeMaker.selectRecipe(1); // Assuming selectRecipe method in CoffeeMaker sets the selected recipe
        coffeeMaker.addMoney(300); // Add more than enough money
        
        // Assert: Verify interactions with RecipeBook and other expectations
        assertTrue(coffeeMaker.makeCoffee());
        
        // Verify that getAmtChocolate(), getAmtCoffee(), getAmtMilk(), and getPrice() are called once for selected recipe
        verify(recipeBook, times(1)).getRecipe(1);
        verify(recipeBook, times(1)).getAmtChocolate();
        verify(recipeBook, times(1)).getAmtCoffee();
        verify(recipeBook, times(1)).getAmtMilk();
        verify(recipeBook, times(1)).getPrice();
        
        // Verify that getAmtChocolate(), getAmtCoffee(), getAmtMilk(), and getPrice() are never called for other recipes (e.g., recipe number 2)
        verify(recipeBook, never()).getRecipe(2);
        verify(recipeBook, never()).getAmtChocolate();
        verify(recipeBook, never()).getAmtCoffee();
        verify(recipeBook, never()).getAmtMilk();
        verify(recipeBook, never()).getPrice();
    }
}
