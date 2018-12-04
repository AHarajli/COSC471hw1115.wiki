Welcome to the COSC471hw1115 wiki!
/*Alaa Harajli 
 * COSC 471 Tuesday Thursday 12:00-1:50pm
 * hw1115’
 * 
 */
public class Driver {

	public static void main(String[] args) {
		// TODO Auto-generated method stub
	
		
		equiJoin t=  new equiJoin();
		t.populateTableR();
		t.pupulateTableS();
		t.equiJoin();
		t.printTableR();
	}
	

}

import java.util.ArrayList;
import java.util.Hashtable;

/*
 * Class design to create the tables and handle populating them aswell as handeling the equijoin of the 
 * tables
 * 
 */
public class equiJoin {
	ArrayList<Object> TableR = new ArrayList<>();
	Hashtable TableS =new Hashtable(10000); // sets hashtable size to 10000
	ArrayList<Object> OverflowTable=new ArrayList<>(); //overflowtable to handle collisons if needed
	long uniqueIntR=buildUniquelong(15);
	long uniqueIntS=buildUniquelong(15);
	int x =13;
	int index= Integer.hashCode(x);		
	public void pupulateTableS() {
		TableS.put(3, buildNonUniqeint(20));
		TableS.put(2,createStringlength(1000, "a"));
		TableS.put(1, buildUniquelong(15));
	}
	public void populateTableR() {
		
		TableR.add(buildNonUniqeint(20));
		TableR.add(createStringlength(1000, "a"));
		TableR.add(buildUniquelong(15));
	}
	public void equiJoin() {
		if(TableS.containsValue(20)&&TableR.contains(20)){
			TableS.put(0, TableR.get(2));
			
		}
	}
	public void printTableR() {
		System.out.println(TableR.toString());
		System.out.println(TableS.values());
	}
	// used to enter in a non unique int
	public int buildNonUniqeint(int x) {
		return x;
	}
	// used to build a non unique string 
	public String createStringlength(int i,String c) {
		String b=c;
		String longerString = c;
		for(int t=0;t<i;t++) {
		 longerString =b.concat(longerString); 
		}
		return longerString;
	}
	// used to create a 64 bit long int that is unique
	public long buildUniquelong(long x) {
		long t=x;
		t=(long) (Math.random()*100);
		return t;
		
	}
	
}


