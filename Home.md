**Example class:**

~~~ java
public class Test 
{
	public static void main(String[] args) 
	{
		// show toast
		Toast t = new Toast( "Testing, 1,2,3...", Toast.TWO_SECONDS ).showToast();
		
		try { Thread.sleep( 4000 ); } 
		catch ( InterruptedException ignored ) {}
		
		// show again
		t.getToastLabel().setFont( new Font(Font.MONOSPACED, Font.PLAIN, 30) );
		t.getToastLabel().setBackground( Color.WHITE );
		t.getToastLabel().setForeground( Color.BLACK );		
		t.showToast();
	}
}
~~~ 

***
