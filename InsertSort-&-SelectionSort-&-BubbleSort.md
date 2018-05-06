public class Sort {

### insert Sort
	public static void insertSort(int[] num) {
		int temp;
		for(int i =1; i<num.length;i++) {
			for(int j =i; j>0;j--) {
				if(num[j]<num[j-1]) {
					temp = num[j];
					num[j]=num[j-1];
					num[j-1]=temp;
				}
			}
		}
	}
	
### selection sort
	public static void selectionSort(int[] num) {
		for(int i=0; i<num.length;i++) {
			int index =i;
			for(int j =i+1;j<num.length;j++) {
				if(num[j]< num[index]) {
					int temp = num[index];
					num[index] = num[j];
					num[j]=temp;
				}
			}
		}
	}
	
### bubble sort
	public static void bubbleSort(int[] num) {
		int temp ;
		for(int i =num.length;i>0;i--) {
			for(int j =0; j<i-1;j++) {
				if(num[j] >num[j+1]) {
					temp = num[i];
					num[i] = num[i+1];
					num[i+1] = temp;
				}
				
			}
		}
	}
}
