https://yuihuang.com/cpe-level-1-49/

0、9、10、14、15、18、21、24、28、30、32、35、38、42、44、45



> ### 0. Sort! Sort!! and Sort!!! 
>

```c++
#include <bits/stdc++.h>
using namespace std;

// 定義一個名為 List 的結構體，用來儲存數字、mod 值、奇偶性
struct List{
    int num;
    int mod;
    int Even_Odd;
};

// 定義一個名為 cmp 的函式，用來比較兩個 List 結構體的大小
bool cmp(List a, List b){
    if(a.mod == b.mod) {
        if(a.Even_Odd == 0 && b.Even_Odd == 0){
            return a.num < b.num;
        }
        else if(a.Even_Odd == 1 && b.Even_Odd == 1){
            return a.num > b.num;
        }
        else if(a.Even_Odd == 1 && b.Even_Odd == 0){
            return true;
        }
        else{
            return false;
        }
    }
    return a.mod < b.mod;
}

int main(){
    int N, M;
    int i;
    int temp;

    while(cin >> N >> M){
        cout << N << " " << M << endl;
        if(N == 0 && M == 0){
            break;
        }
        else{
            vector<List> v; // 宣告一個名為 v 的 vector，其中存放著 List 結構體。
            // 透過 for 迴圈，從鍵盤輸入 N 個數字，每輸入一個數字，就將其存入 List 結構體中，並放入 vector 中。
            for(i = 0; i < N; i++){
                cin >> temp;
                v.push_back({temp, temp % M, temp & 1});
            }
            // temp % M 這一欄位就是 temp 除以 M 的餘數，也就是 mod 值
            // temp & 1 來判斷 temp 是奇數還是偶數。如果一個數是奇數，那麼在二進位表示下的最後一位就是 1。所以 temp & 1 只會是1或0，若為1即為奇數，若為0則為偶數。
            sort(v.begin(), v.end(), cmp);// 使用 STL 中的 sort 函式，對 vector 中的 List 結構體進行排序。
            for(auto i: v){
                cout << i.num << endl;
            }
        }
    }
    return 0;
}
```

### 1. Vito'sfamily

```c++
#include <bits/stdc++.h>
using namespace std;

int main(){

    int T;  // 定義一個變數 T，用來存放測試資料的組數。
    int r;  // 定義一個變數 r，用來存放每一組測試資料中的數字個數。
    int i, temp; // 定義一個變數 i，用來迴圈中的計數器。另外定義一個變數 temp，用來存放每一個輸入的數字。

    cin >> T; // 輸入測試資料的組數。
	
    // 透過 while 迴圈，重複執行 T 次，也就是處理 T 組測試資料。
    while(T--){ 
        //定義一個名為 v 的 vector，用來存放每一組測試資料中的數字。定義兩個變數 MID 和 SUM，MID 用來存放中位數，SUM 用來存放總和。
        vector<int> v;
        int MID = 0;
        int SUM = 0;

        cin >> r; // 輸入每一組測試資料中的數字個數。
		// 透過迴圈，輸入 r 個數字，並將其存入 vector 中。
        for(i = 0; i < r; i++){
            cin >> temp;
            v.emplace_back(temp);
        }
        // 將 vector 中的數字排序，並取得中位數。
        sort(v.begin(), v.end());
        MID = v[r / 2];
		// 計算出每一個相對關係的年齡與中位數的差距總和，再輸出結果
        for(i = 0; i < r; i++){
            SUM = SUM + abs(MID - v[i]);
        }
        cout << SUM << endl;
    }
    return 0;
}
```

### 2. Hashmat the brave warrior

```c++
#include <iostream>
#include <stdlib.h>
using namespace std;

int main(){
	 int a;
	 int b;
	while(cin >> a >> b){ 
		cout << abs(a-b) << endl; // 顯示出 a 和 b 的絕對值(abs)差
	}
	return 0;
}
```

### 3. Primary Arithmetic 

```c++
#include <iostream>
using namespace std;

int main(){
    long int a,b;
    while(cin>>a>>b){
        if (a==0 && b==0) {break;} // 如果a和b都為0，跳出while循環
        int c(0),counter(0); // 宣告兩個整數變數c和counter，並初始化為0

        // 下面這個while循環是為了檢查兩個數的每一位是否有進位
        // 如果有進位，則counter加1，c設為1，否則c為0
        while (a!=0 || b!=0) // 循環條件為a和b都不等於0
        {
            if((a%10+b%10+c) >= 10) { // 如果a和b的個位數加上c（進位）大於等於10
                counter++; // 進位次數加1
                c=1; // 設定c為1，表示進位
            }
            else {
                c=0; // 設定c為0，表示沒有進位
            }
            a=a/10; // a右移一位，即去掉最低位
            b=b/10; // b右移一位，即去掉最低位
        }
        // 根據進位次數，輸出不同的結果
        if (counter==0){cout<<"No carry operation."<<endl;} // 如果沒有進位，輸出"No carry operation."
        else if (counter==1){cout<<"1 carry operation."<<endl;} // 如果只有一次進位，輸出"1 carry operation."
        else{cout<<counter<<" carry operations."<<endl;} // 如果有多次進位，輸出進位次數和"carry operations."
    }
    return 0; // 結束程式
}
```

### 4. The 3n + 1 problem

```c++
#include <iostream>
using namespace std;

int main()
{
	int i,j;
	while(cin>>i>>j)//輸入測資 
	{
		int count,ans=0,temp;	
		cout<<i<<" "<<j<<" ";//輸出 		
		if(j<i)//i大於j兩者交換 
		{
			temp=i;
			i=j;
			j=temp;			
		}
		
		for(int t=i;t<=j;t++)//t是要計算的數字 
		{
			int k=t;//k是拿來計算用的 
			count=1;//count用來計算有幾個數字產生 
					//k本身就算一個數字			 
			while(k>1)//k等於1就停止 
			{
				if(k%2==0)//若k為偶數就除2 
				{
					k=k/2;
					count=count+1;//產生一個數字就計算一次 
				}
				else//k不為偶數就乘3加1 
				{
					k=3*k+1;
					count=count+1;//產生一個數字就計算一次 
				}
			}
			
			if(count>ans)//計算最多的數字就是答案 
			{
				ans=count;
			}
		}		
		//輸出 
		cout<<ans<<endl;
	}
	return 0;
}
```

### 5. You can say 11 

```c++
#include <iostream>
#include <string>
using namespace std;

int main()
{
	string is1;//數字會很大用字串來處理 
	
	while(cin>>is1)//輸入 
	{
		if(is1=="0")//輸入0代表結束 
		{
			break;
		}
		
		int odd=0,even=0;//odd計算奇數位數的加總 
						 //even計算偶數位數的加總
		for(int i=0;i<is1.length();i++)//計算奇數偶位數加總 
		{
			if(i%2==1)//計算奇數位數加總 
			{
				odd=odd+(is1[i]-'0');//字串某一個字來計算會用ASCII碼
									 //因為數字的ASCII碼相連
									 //所以減掉'0'的ASCII碼就是字串的數字了 
			}
			else
			{
				even=even+(is1[i]-'0');
			}
		}
		
		if((odd-even)%11==0)//奇偶位數整除11就是11的倍數 
		{
			cout<<is1<<" is a multiple of 11."<<endl;
		}
		else
		{
			cout<<is1<<" is not a multiple of 11."<<endl;
		}
	} 
	return 0;
}
```

### 6. Bangla Numbers 

```c++
#include <iostream> // 引入iostream標頭檔
#include <iomanip> // 引入iomanip標頭檔，用於格式化輸出
using namespace std; // 告訴編譯器我們使用標準命名空間

void bangla(long long num) { // 定義一個名為bangla的函數，輸入參數為長整數型別num
    if (num >= 10000000) { // 如果num大於等於10000000
        bangla(num / 10000000); // 遞歸調用bangla函數，傳入num/10000000的值
        cout << " kuti"; // 輸出"kuti"
        num %= 10000000; // num取模10000000的值，即獲取num的後7位
    }
    if (num >= 100000) { // 如果num大於等於100000
        bangla(num / 100000); // 遞歸調用bangla函數，傳入num/100000的值
        cout << " lakh"; // 輸出"lakh"
        num %= 100000; // num取模100000的值，即獲取num的後5位
    }
    if (num >= 1000) { // 如果num大於等於1000
        bangla(num / 1000); // 遞歸調用bangla函數，傳入num/1000的值
        cout << " hajar"; // 輸出"hajar"
        num %= 1000; // num取模1000的值，即獲取num的後3位
    }
    if (num >= 100) { // 如果num大於等於100
        bangla(num / 100); // 遞歸調用bangla函數，傳入num/100的值
        cout << " shata"; // 輸出"shata"
        num %= 100; // num取模100的值，即獲取num的後2位
    }
    if (num)
        cout << " " << num; // 如果num不為0，輸出num
}

int main() {
    long long num;
    long long countCase = 0; // 初始化測試用例的計數器為 0

    while (cin >> num) { // 讀入數字，直到輸入結束
        cout << setw(4) << right << ++countCase << "."; // 印出測試用例編號
        if (num) // 如果數字不為 0
            bangla(num); // 轉換並印出該數字
        else
            cout << " 0"; // 否則印出 0
        cout << endl; // 換行
    }
    return 0; // 程式結束
}
```

### 7. List of Conquests 

```c++
#include <iostream>
#include <string>
#include <algorithm>
#include <sstream>
using namespace std;

int main()
{
	int n;
	cin>>n;//輸入測資數量
	 
	string is1,cs1,cs2[n]={""};
	int cn1[n]={0},i,t,max=0;
	stringstream ss;
	
	getline(cin,is1);//cin接 getline會有問題 
					 //所以要多打一次 getline
	for(i=0;i<n;i++)
	{
		getline(cin,is1);//輸入國家人名 
		cs1.assign(is1,0,is1.find(" ",0));//提取國家名字 
		
		//assign是從別的字串提取某部份給該字串
		//find是從指定位置開始找到雙引號裡的字，之後回傳該位置 
		//所以這裡是cs1為is1的第0個位置開始到is1空白的位置
										  
		for(t=0;t<=i;t++)//比對國家名 
		{
			if(cs2[t]==cs1)//國家名一樣 
			{
				cn1[t]=cn1[t]+1;//計算出現次數 
				break;
			}
			else if(cs2[t]=="")//找不到已記錄的國家名 
			{
				cs2[t]=cs1;//記錄國家名 
				cn1[t]=cn1[t]+1;//計算數量
				 
				if(t>max)//計算最多出現幾個國家 
				{
					max=t;
				}
				break;
			}
		}
	}
	
	for(i=0;i<=max;i++)//將數字合併字串裡 
	{				   //排列之後才不會亂掉 
		ss.str("");//清空字串流 
		ss<<cn1[i];//數字輸入到字串流裡 
		cs2[i]=cs2[i]+" "+ss.str();//合併 
	}
	
	sort(cs2,cs2+(max+1));//排列 
	
	for(i=0;i<=max;i++)//輸出 
	{
		cout<<cs2[i]<<endl;
	}
	return 0;
}
```

### 8. What's Cryptanalysis? 

```c++
#include <iostream>
#include <string>
using namespace std;

void swap (int *a,int *b,string *c,string *d)//交換的函式 
{
	int temp=*a;
	*a=*b;
	*b=temp;
	string st=*c;
	*c=*d;
	*d=st;
}

int main()
{
	int n;
	cin>>n;//輸入測資數量
	 
	string is1,cs1[26]={""};
	int cn1[26]={0},i,t;
	
	getline(cin,is1);//cin接 getline會有問題 
					 //所以要多打一次 getline
					 
	for(i=0;i<26;i++)//陣列產生英文字 
	{				 //利用ASCII碼來產生 
		cs1[i]='A'+i;
	}
	
	while(n--)
	{
		getline(cin,is1);//輸入句子
		
		for (i= 0;i<is1.length();i++)//一個個比對 
		{
			if(is1[i]>='a'&&is1[i]<='z')//先統一轉換成大寫 
			{
				is1[i]=is1[i]-32;
			}
			if(is1[i]>='A'&&is1[i]<='Z')//計算次數 
			{							 
				cn1[is1[i]-65]=cn1[is1[i]-65]+1;//A和0的ASCII碼相差65
			}                                   //所以相減就可以了
		}
	}
	
	for(i=0;i<26;i++)//按照題目要求排列 
	{				 //氣泡排序法又來了 
		for(t=0;t<26-i-1;t++)
		{
			if(cn1[t]<cn1[t+1])//出現次數較少排到後面 
			{
				swap(&cn1[t],&cn1[t+1],&cs1[t],&cs1[t+1]);
			}
			
			//題目還有第二個條件不過我們已經照字母順序排好了
			//所以不用再排序了 
		}
	}
	
	
	for(i=0;i<26;i++)//輸出 
	{
		
		if(cn1[i]==0)//出現次數多的排到前面 
		{			 //所以出現次數為0就代表後面都不用輸出了 
			break;
		}
		
		cout<<cs1[i]<<" ";
		cout<<cn1[i]<<endl;
	}
	return 0;
}
```

> ### 9. Decode the Mad man 
>

```c++
#include <iostream>
#include <string>
using namespace std;
int main()
{
	string cs1=" `1234567890-=qwertyuiop[]asdfghjkl;'zxcvbnm,./";
	//建立比對用的字串，先按空白鍵，之後從鍵盤左邊按到右邊就對了。 
	string is1;
	while(getline(cin,is1))//輸入
	{
		
		for(int i=0;i<is1.length();i++)//開始一個一個比對 
		{
			if(is1[i]>='A'&&is1[i]<='Z')//先大寫換成小寫 
			{
				is1[i]=is1[i]+32;
			}
			
			for(int t=0;t<cs1.length();t++)//逐一比對cs1 
			{
				if(is1[i]==cs1[0])//空白鍵不用轉換 
				{
					cout<<" ";
					break;
				}
				
				else if(is1[i]==cs1[t])//輸出左邊兩個鍵盤的字 
				{
					cout<<cs1[t-2];
					break;
				}
			}
		}
		cout<<endl;//換行 
	}
	return 0;
}
```

> ### 10. Summing Digits
>

```c++
#include <iostream>
using namespace std;

int cal (long long x)//計算的函式 
{
	int sum=0;
	while(x)//每個位數加總 
	{
		sum=sum+x%10;//sum與x最左邊的數相加 
		x=x/10;
	}
	
	if(sum>=10)//如果還是大於10要再加總一次 
	{
		sum=cal(sum);
	}
	
	return sum; 
}

int main()
{
	long long in1;
	
	while(cin>>in1)
	{
		if(in1==0)//輸入0結束 
		{
			break;
		}
		
		cout<<cal(in1)<<endl;//輸出結果 
	}
	
	return 0;
}
```

### 11. Common Permutation 

```c++
#include <iostream>
#include <string>
#include <algorithm>
using namespace std;

int main()
{
	string a,b;//輸入用字串 
	int i,t;//方便用 
	
	while(getline(cin, a))//輸入資料 
	{
		getline(cin, b);//輸入資料
		
		string re[1000]={""};//記錄用陣列 
		
		for(i=0;i<a.length();i++)//使用雙重迴圈比對 
		{
			for(t=0;t<b.length();t++)
			{
				if(a[i]==b[t])//找到重複的字 
				{									  
					re[i]=a[i];//紀錄 
					b.erase(t,1);//擦掉該字避免重複找查 
					break;//直接結束第二個迴圈， 理由同上 
				}
			}
		}
		
		sort(re,re+1000);//排序 
		
		for(i=0;i<1000;i++)//輸出 
		{
			cout<<re[i];
		}
		
		cout<<endl;//記得換行 
	}
	return 0;
	
}
```

### 12. Rotating Sentences 

```c++
#include <iostream>
#include <string>
using namespace std;
 
int main()
{
    string a,is1[100]={""};//輸入用字串 
    int i=0,t;//方便用 
    int num,maxlen=0;//num計算有幾個句子 
                     //maxlen計算最長句子長度 
    while(getline(cin,a))//輸入資料 
    {
    	is1[i]=a;
        if(is1[i].length()>maxlen)//取得最長句子的長度 
        {
            maxlen=is1[i].length();
        }
        i++;
    }
     
    num=i;//紀錄句子數量 
     
    for(i=0;i<maxlen;i++)//開始翻轉囉 
    {                    //i代表列 
        int gap=0;//計算空白用的 
        for(t=num-1;t>=0;t--)//t代表行 
        {                    //num代表句子數量，所以t必須減1才符合陣列要求 
            if(i>=is1[t].length())//如果超出該句長度 
            {                     //就先計算要以多少空白作為代替 
                gap++;
            }
            else
            {
                while(gap>0)//先輸出空白以代替完結句子 
                {
                    cout<<" ";
                    gap--;
                }
                cout<<is1[t][i];//再輸出該句子的字 
            }
        }
        cout<<endl;//換行 
    }
    return 0;
}
```

### 13. TeX Quotes 

```c++
#include <iostream>
#include <string>
using namespace std;

int main()
{
	string is1;//輸入用字串 
	int i=0;//方便用 
	int side=0;//side為0代表現在是左邊的雙引號
			   //side為1就是右邊 
	while(getline(cin,is1))//輸入資料 
	{
		
		for(i=0;i<is1.length();i++)
		{
			if(is1[i]=='"'&&side==0)//左邊的雙引號 
			{
				cout<<"``";
				side=1;
			}
			else if(is1[i]=='"'&&side==1)//右邊雙引號 
			{
				cout<<"''";
				side=0;
			}
			else//沒雙引號 
			{
				cout<<is1[i];
			}
		}
		cout<<endl;//換行 
	}
	return 0;
}
```

> ### 14. Doom's Day Algorithm 
>

```c++
#include <iostream>                    // 引入標準輸入輸出函式庫
using namespace std;                   // 使用標準命名空間
 
int doom[13] = {-1, 10, 21, 7, 4, 9, 6, 11, 8, 5, 10, 7, 12};  // 宣告doom陣列，儲存每個月份的基準日
string date[] = {"Monday", "Tuesday", "Wednesday", "Thursday", "Friday", "Saturday", "Sunday"};  // 宣告date陣列，儲存每一週的星期幾
 
int main() {                           // 主函式
    ios_base::sync_with_stdio(0);      // 關閉stdio流同步，提升I/O效率
    cin.tie(0);                        // 解除cin和cout的綁定，提升I/O效率
    int T, m, d;                       // 宣告整數變數T、m、d，T為測試資料的組數，m為月份，d為日期
    cin >> T;                          // 讀入測試資料的組數
    while (T--) {                      // 模擬T次測試
        cin >> m >> d;                 // 讀入月份和日期
        int delta = (d - doom[m]) % 7; // 計算基準日到該日期的星期幾
        if (delta >= 0){               // 如果delta大於等於0
            cout << date[delta] << "\n"; // 輸出對應的星期幾
        } else {                       // 如果delta小於0
            cout << date[7 + delta] << "\n"; // 輸出對應的星期幾
        }
    }
    return 0;                          // 結束程式
}
```

> ### 15. Jolly Jumpers 
>

```c++
#include <iostream>
#include <cstring>
using namespace std;
 
int main() {
    int n;
    while (cin >> n){
        int pre, now;
        int d[n]; // 宣告一個大小為 n 的整數陣列 d
        for (int i = 0; i < n; i++) {
            d[i] = 0; // 將陣列 d 的每一個元素初始化為 0
        }
        cin >> pre; // 讀入第一個數字
        for (int i = 1; i < n; i++){
            cin >> now; // 讀入目前的數字
            d[abs(now - pre)]++; // 計算差的絕對值，並將該元素 +1
            pre = now;  // 記錄前一個數字
        }
        bool flag = true;
        for (int i = 1; i < n; i++) {
            if (d[i] != 1) {  // 如果有任一元素不等於 1，就不是 Jolly
                flag = false;
                break;
            }
        }
        if (flag) cout << "Jolly\n"; // 如果是 Jolly，輸出 "Jolly"
        else cout << "Not jolly\n"; // 如果不是 Jolly，輸出 "Not jolly"
    }
    return 0;
}
```

### 16. What is the Probability? 

``` c++
#include <iostream>
#include <iomanip>
#include <cmath>
using namespace std;
 
int main() {
    ios_base::sync_with_stdio(0); // 關閉流同步，加速輸入和輸出
    cin.tie(0); // 減少cin物件的使用時和其他輸入流同步的開銷
    int S, N, K;
    double p;
    cin >> S; // 讀取測資組數
    while (S--){ // 執行S組測試
        cin >> N >> p >> K; // 讀取N、p、K
        if (p == 0) { // 如果p=0，直接輸出0.0000
            cout << "0.0000\n";
            continue; // 跳過本次迴圈
        }
        double first = pow(1.0 - p, K-1) * p;  // 計算第一項機率
        double r = pow(1.0 - p, N);  // 計算公比
        cout << fixed << setprecision(4) << // 設定小數點後四位輸出
        first / (1.0 - r) << "\n";  // 輸出機率
    }
    return 0;
}
```

### 17. The Hotel with Infinite Rooms 

```c++
#include <iostream>
using namespace std;
 
int main() {
    ios_base::sync_with_stdio(0); // 關閉cin和cout的同步，提高輸入輸出的效率
    cin.tie(0); // 解除cin和cout的綁定，進一步提高輸入輸出的效率
    long long S, D, cnt; // 宣告三個變量：S、D、cnt，均為長整數型別
    while (cin >> S >> D){ // 循環讀取S和D，直到沒有更多輸入為止
        cnt = S; // 將cnt的初始值設為S
        D -= S; // 從D中減去S，得到還需要減去的值
        while (D > 0){ // 當還需要減去的值大於0時，進入循環
            cnt++; // cnt自增1
            D -= cnt; // 從D中減去cnt，繼續計算還需要減去的值
        }
        cout << cnt << "\n"; // 輸出cnt的值，並換行
    }
    return 0; // 返回0，表示程序執行成功
}
```

> ### 18. 498-bis
>

```c++
#include <iostream>
#include <string>
#include <sstream>
#include <vector>
#include <algorithm>
using namespace std;
 
string s; // 定義字符串s，用於存儲輸入的一行字符串
int x; // 定義整型變量x，用於存儲輸入的x值
vector <int> v; // 定義一個vector容器v，用於存儲輸入的一行數字
 
int main() {
    while (cin >> x){ // 循環讀入x值，直到沒有更多輸入為止
        getline(cin, s); // 讀入一行字符串並忽略掉
        getline(cin, s); // 讀入一行字符串，存儲到s中
        stringstream ss(s); // 將s轉換為stringstream對象ss，方便將字符串轉換為數字
        v.clear(); // 清空vector容器v
        while (ss >> s){ // 將ss中的字符串轉換為數字，存儲到v中
            v.push_back(stoi(s));
        }
        v.pop_back(); // 刪除v中的最後一個元素，因為它是空字符串
        reverse(v.begin(), v.end()); // 將v中的元素反轉
        long long mul = 1; // 定義長整型變量mul，初始值為1
        int ans = 0; // 定義整型變量ans，初始值為0
        for (int i = 0; i < v.size(); i++){ // 循環計算答案
            ans += v[i]*(i+1)*mul; // 將第i個數字乘以i+1和mul的乘積加到ans中
            mul *= x; // 將mul乘以x
        }
        cout << ans << "\n"; // 輸出答案
    }
}
```

### 19. Odd Sum 

```c++
#include<iostream>
using namespace std;
 
int main(){
    int T; // 定義整型變量T，表示測試用例的數量
    cin >> T; // 讀入測試用例的數量
    for (int i = 1; i <= T; i++) { // 遍歷每個測試用例
        int a, b; // 定義整型變量a和b，表示輸入的兩個數字
        cin >> a >> b; // 讀入兩個數字
        if (a % 2 == 0) { // 如果a是偶數，將a加1
            a += 1;
        }
        if (b % 2 == 0) { // 如果b是偶數，將b減1
            b -= 1;
        }
        int num=(b-a)/2+1; // 計算區間[a,b]中奇數的個數
        int total; // 定義整型變量total，表示區間[a,b]中所有奇數的和
        total=(a+b)/2*num; // 計算區間[a,b]中所有奇數的和
        cout << "Case " << i << ": "; // 輸出測試用例的編號
        cout << (a + b) / 2 * ((b - a) / 2 + 1) << "\n"; // 輸出區間[a,b]中所有奇數的和
    }
}
```

### 20. Beat the Spread! 

```c++
#include <iostream>
using namespace std;
 
int main() {
    ios_base::sync_with_stdio(0); // 關閉同步流，提高輸入輸出速度
    cin.tie(0); // 解除 cin 和 cout 的綁定，提高輸入輸出速度
    int T, s, d; // 定義整型變量T，s和d，分別表示測試用例的數量，兩個數字的和，兩個數字的差
    cin >> T; // 讀入測試用例的數量
    while (T--){ // 遍歷每個測試用例
        cin >> s >> d; // 讀入兩個數字
        if ((s + d) % 2 || s < d) // 如果兩個數字的和為奇數或者s小於d，輸出 impossible
            cout << "impossible\n";
        else { // 否則，輸出答案
            cout << (s+d)/2 << " " << (s-d)/2 << "\n";
        }
    }
    return 0;
}
```

> ### 21. Symmetric Matrix 
>

```c++
#include <iostream>
using namespace std;
 
int main() {
    ios_base::sync_with_stdio(0);
    cin.tie(0);
    int T, n;
    char ch;
    cin >> T; // 讀取測試資料組數
    for (int Case = 1; Case <= T; Case++){
        cin >> ch >> ch >> n; // 讀取陣列大小
        long long a[n][n]; // 宣告二維陣列
        bool flag = true; // 標記是否為非負數矩陣
        for (int i = 0; i < n; i++){
            for (int j = 0; j < n; j++){
                cin >> a[i][j]; // 讀取陣列元素
                if (a[i][j] < 0) flag = false; // 檢查陣列元素是否為負數
            }
        }
        cout << "Test #" << Case << ": "; // 輸出測試編號
        if (!flag){ // 若有負數則為非負數矩陣
            cout << "Non-symmetric.\n";
            continue; // 跳至下一筆測試資料
        }
         
        for (int i = 0; i <= n/2; i++){ // 判斷是否為對稱矩陣
            for (int j = 0; j < n-i; j++){
                if (a[i][j] != a[n-1-i][n-1-j]){
                    flag = false;
                    break;
                }
            }
        }
        if (flag) cout << "Symmetric.\n"; // 是對稱矩陣
        else cout << "Non-symmetric.\n"; // 不是對稱矩陣
    }
    return 0;
}
```

### 22. Square Numbers 

```c++
#include <iostream>
#include <cmath> // 包含開根號的函式庫
using namespace std;
  
int main() {
    ios_base::sync_with_stdio(0); // 關閉同步流，加速 cin、cout 的輸入輸出
    cin.tie(0); // 關閉 cin 與 cout 的關聯，提高輸入輸出效率
    int a, b; // 宣告兩個整數變數 a 和 b
    while (cin >> a >> b && a + b){ // 當讀入的 a 和 b 不為 0 時繼續執行
        int n1 = sqrt(a); // 計算 a 的平方根
        int n2 = sqrt(b); // 計算 b 的平方根
        if (n1*n1 != a) n1++; // 如果 a 不是完全平方數，則平方根加 1
        cout << n2 - n1 + 1 << "\n"; // 輸出完全平方數個數
    }
    return 0;
}
```

### 23. B2-Sequence

```c++
#include <iostream>
using namespace std;
#define maxn 20005  // 最大的數字總和
 
int main() {
    int n, Case = 1;  // Case 表示第幾個測試案例
    while (cin >> n) {  // 讀入測試案例數量
        int b[n], sum[maxn];  // b 紀錄每個數字，sum 紀錄總和是否出現過
        for (int i = 0; i < n; i++) {
            cin >> b[i];
        }
        for (int i = 0; i < maxn; i++) {  // 將 sum 陣列全部初始化為 0
            sum[i] = 0;
        }
        bool flag = true;  // 用 flag 變數紀錄是否為 B2-Sequence
        for (int i = 0; i < n; i++) {
            for (int j = i; j < n; j++) {
                int x = b[i] + b[j];  // 計算總和
                if (sum[x]) {  // 如果總和出現過
                    flag = false;
                    break;
                } else {  // 否則紀錄此總和已經出現過
                    sum[x] = 1;
                }
            }
            if (!flag) break;  // 如果發現不是 B2-Sequence 就不需要繼續找
        }
        if (flag) cout << "Case #" << Case++ << ": It is a B2-Sequence.\n\n";  // 如果是 B2-Sequence 則輸出訊息
        else cout << "Case #" << Case++ << ": It is not a B2-Sequence.\n\n";  // 否則輸出訊息
    }
    return 0;
}

```

> ### 24. Back to High School Physics 
>

```c++
#include <iostream> // 引入輸入輸出函式庫
using namespace std; // 使用標準命名空間

int main() {
    int v, t; // 宣告整數變量 v 和 t
    while (cin >> v >> t){ // 當讀取到 v 和 t 時進入迴圈
        cout << 2 * v * t << "\n"; // 輸出 2*v*t 的值和換行符號
    }
    return 0; // 返回0，結束程式
}
```

### 25. An Easy Problem! 

```c++
#include <iostream>
using namespace std;

int main() {
    int sum, mx, temp; // 宣告整數變量 sum, mx, temp
    string s; // 宣告字符串 s
    while (getline(cin, s)){ // 當讀取到一行輸入時進入迴圈
        sum = 0; // 將 sum 設為0
        mx = 1; // 將 mx 設為1
        int i; // 宣告整數變量 i
        for (i = 0; i < s.size(); i++) { // 遍歷字符串 s
            if (s[i] >= '0' && s[i] <= '9') { // 如果是數字
                temp = s[i] - '0'; // 轉換成數字
            }
            else if (s[i] >= 'A' && s[i] <= 'Z') { // 如果是大寫字母
                temp = s[i] - 'A' + 10; // 轉換成10進制數字
            }
            else if (s[i] >= 'a' && s[i] <= 'z') { // 如果是小寫字母
                temp = s[i] - 'a' + 36; // 轉換成10進制數字
            }
            else continue; // 如果是其他字符則跳過

            if (mx < temp)
                mx = temp; // 更新 mx 的值為最大的數字
            sum += temp; // 更新 sum 的值
        }

        for (i = mx; i < 62; i++) // 從 mx 開始遍歷到 62
            if (!(sum % i)) { // 如果 sum 能被 i 整除
                cout << i + 1 << "\n"; // 輸出 i+1 和換行符號
                break;
            }

        if (i == 62)
            cout << "such number is impossible!\n"; // 如果找不到合適的 i，輸出錯誤信息
    }
    return 0;
}
```

### 26. Fibonaccimal Base 

```c++
#include <iostream>
using namespace std;

int main()
{
	int fib[39],i,n,in1;
	
	fib[0]=1;
	fib[1]=2;
	for(i=2;i<39;i++)//產生費氏數列 
	{
		fib[i]=fib[i-1]+fib[i-2];
	}
	
	cin>>n;//輸入測資數量 
	while(n--) 
	{
		cin>>in1;//輸入測資
		cout<<in1<<" = ";//照格式輸出 
		
		int flag=0;
		
		for(i=38;i>=0;i--)//將輸入的數字減去費氏數列的數 
		{				  //如果為正就輸出1 
			if(in1-fib[i]>=0)
			{
				cout<<"1";
				in1=in1-fib[i];
				flag=1;//找到第一個1之後才可以輸出0 
			}
			else if(flag==1)
			{
				cout<<"0";
			}
		}
		cout<<" (fib)"<<endl;//輸出結尾 
	}
	return 0;
}
```

### 27. Funny Encryption Method 

```c++
#include <iostream>
using namespace std;

int main() {
    int T, N; 
    cin >> T; // 讀入測試資料的數量

    while (T--) { // 執行測試資料的迴圈
        cin >> N; // 讀入一個整數 N
        int X1 = N; // 把 N 存到 X1 中
        int b1 = 0; // 用來計算 N 的二進位表示法中有幾個 1 的變數 b1

        while (X1) { // 計算 N 的二進位表示法中有幾個 1
            b1 += X1 & 1; // 用 AND 運算子計算最後一個位元是否為 1
            X1 >>= 1; // X1 右移一個位元
        }

        int X2 = 0; // 用來存轉換成十六進位的整數
        int mul = 1; // 用來計算每個位元的權重
        X1 = N;

        // 將 N 轉換成十六進位
        while (X1) { // 計算十六進位的值 X2
            X2 += (X1 % 10) * mul; // 把最後一位數轉換成十六進位後加到 X2 中
            X1 /= 10; // 把最後一位數從 N 中移除
            mul *= 16; // 計算下一個位元的權重
        }

        int b2 = 0; // 用來計算 X2 的二進位表示法中有幾個 1 的變數 b2

        // 計算 X2 的二進位表示法中有幾個 1
        while (X2) { 
            b2 += X2 & 1; // 用 AND 運算子計算最後一個位元是否為 1
            X2 >>= 1; // X2 右移一個位元
        }

        cout << b1 << " " << b2 << "\n"; // 輸出 b1 和 b2
    }

    return 0; // 結束程式
}
```

> ### 28. Parity 
>

```c++
#include <iostream>
#include <algorithm>
using namespace std;
 
int main() {
    int I, n; // 宣告整數 I 和 n
    while (cin >> I) { // 重複讀取 I 的值
        if (I == 0) break; // 如果 I 為 0 則結束迴圈
        string B = ""; // 宣告空字串 B
        n = I; // 設定 n 為 I
        int cnt = 0; // 設定計數器 cnt 為 0
        while (n){ // 當 n 不為 0 時
            cnt += (n & 1); // 若 n 的二進位位元為 1 則計數器加 1
            B += '0' + (n & 1); // 將 n 的二進位位元轉為字元加入字串 B
            n >>= 1; // n 右移一位
        }
        reverse(B.begin(), B.end()); // 將字串 B 反轉
        cout << "The parity of " << B << " is " << cnt << " (mod 2).\n"; // 輸出結果
    }
    return 0; // 程序結束
}
```

### 29. Cheapest Base 

```c++
#include <iostream>
#include <map>
using namespace std;
 
int main() {
    ios_base::sync_with_stdio(0); //加速cin/cout用
    cin.tie(0);
    int T, cost, Q, x;
    cin >> T; //讀取測試資料組數
    for (int Case = 1; Case <= T; Case++){ //處理每一組測試資料
        if (Case > 1) cout << "\n"; //若不是第一筆資料則先輸出換行
        map <int, int> mp; //使用map來儲存各進位數的成本
        for (int i = 0; i < 36; i++){
            cin >> cost; //讀入每個進位數的成本
            mp[i] = cost; //儲存到map裡
        }
        cout << "Case " << Case << ":\n"; //輸出目前測試資料的編號
        cin >> Q; //讀取此測試資料的詢問次數
        while (Q--){ //處理每個詢問
            cin >> x; //讀取欲轉換的數字
            cout << "Cheapest base(s) for number " << x << ":"; //輸出提示訊息
            int mn =  0x7FFFFFFF; //用來記錄最小成本
            map <int,int> ans; //用來儲存每個進位數的成本
            for (int i = 2; i <= 36; i++){ //枚舉2到36進位
                int n = x;
                cost = 0;
                while (n){ //將數字轉換成當前進位下的數字，計算轉換成當前進位所需的成本
                    cost += mp[n % i];
                    n /= i;
                }
                ans[i] = cost; //將成本儲存到map裡
                mn = min(mn, cost); //更新最小成本
            }
            for (int i = 2; i <= 36; i++){ //輸出最小成本的進位數
                if (ans[i] == mn) cout << " " << i;
            }
            cout << "\n"; //換行
        }
    }
    return 0;
}
```

> ### 30. Hartals 
>

```c++
#include <iostream>
#include <cstring>
using namespace std;

int main() {
    int T, N, P, h;
    cin >> T; // 讀取測資組數
    while (T--){
        cin >> N >> P; // 讀取 N 和 P
        int a[N+1];
        memset(a, 0, sizeof(a)); // 初始化 a 全為 0
        for (int i = 0; i < P; i++){ // 讀取 P 個數字
            cin >> h;
            for (int j = h; j <= N; j+=h){ // 將 h 的倍數標記為 1
                a[j] = 1;
            }
        }
        for (int i = 6; i <= N; i+=7){ // 週六的倍數標記為 0
            a[i] = 0;
        }
        for (int i = 7; i <= N; i+=7){ // 週日的倍數標記為 0
            a[i] = 0;
        }
        int sum = 0;
        for (int i = 1; i <= N; i++){ // 計算標記為 1 的數字個數
            sum += a[i];
        }
        cout << sum << "\n"; // 輸出結果
    }
    return 0;
}
```

### 31. All You Need Is Love 

```c++
#include <iostream>
using namespace std;
 
// 計算 x 與 y 的最大公因數
int mygcd(int x, int y){
    while ((x %= y) && (y %= x));
    return x + y;
}
 
int main() {
    int N;
    string S1, S2;
    cin >> N;
    for (int Case = 1; Case <= N; Case++){
        cin >> S1 >> S2;
        int n1 = 0, n2 = 0;
        for (int i = 0; i < S1.size(); i++){
            n1 *= 2;
            n1 += S1[i] - '0'; // 將二進制轉換成十進制
        }
        for (int i = 0; i < S2.size(); i++){
            n2 *= 2;
            n2 += S2[i] - '0'; // 將二進制轉換成十進制
        }
        cout << "Pair #" << Case; // 輸出情侶的編號
        if (mygcd(n1, n2) > 1) cout << ": All you need is love!\n"; // 判斷最大公因數是否大於 1
        else cout << ": Love is not all you need!\n";
    }
    return 0;
}
```

> ### 32. Divide, But Not Quite Conquer!
>

```c++
#include <iostream>
#include <vector>
using namespace std;
 
int main() {
    int n, m;
    while (cin >> n >> m){ // 讀入 n 和 m，持續讀入直到 EOF
        vector <int> ans; // 建立一個 vector 來存放答案
        bool boring = false; // 設定變數表示數列是否無聊
        if (n == 0 || m == 0) boring = true; // 若 n 或 m 為 0，直接判斷數列無聊
        else {
            ans.push_back(n); // 先將 n 加入答案 vector 中
            while (n > 1) {
                if (n%m == 0){ // 若 n 可以整除 m，將 n 除以 m 後加入答案 vector 中
                    n /= m;
                    ans.push_back(n);
                } else { // 若 n 無法整除 m，表示數列無聊
                    boring = true;
                    break;
                }
            }
        }
        if (boring) cout << "Boring!\n"; // 若數列無聊，輸出 Boring!
        else {
            for (auto i: ans) cout << i << " "; // 若數列不無聊，輸出答案 vector 中的數字
            cout << "\n";
        }
    }
    return 0;
}

```

### 33. Simply Emirp 

```c++
#include <iostream>
using namespace std;
int p[1000005]; // 宣告一個大小為 1000005 的整數陣列 p，用於標記質數和非質數

int main() {
    p[1] = 1; // 將 1 標記為非質數
    for (int i = 2; i < 1000005; i++){ // 從 2 開始枚舉數字
        if (p[i] == 0){ // 如果 i 是質數
            for (int j = i+i; j < 1000005; j+=i){ // 將 i 的倍數標記為非質數
                p[j] = 1;
            }
        }
    }
    int N, N1, N2; // 宣告變數 N、N1、N2
    while (cin >> N){ // 讀入整數 N，並不斷執行以下的程式
        N1 = N; // 將 N 複製到 N1
        N2 = 0; // 初始化 N2 為 0
        while (N1){ // 反轉 N，存到 N2 中
            N2 *= 10;
            N2 += N1 % 10;
            N1 /= 10;
        }
        if (p[N]) cout << N << " is not prime.\n"; // 如果 N 不是質數，輸出 "N is not prime."
        else if (N2 != N && p[N2] == 0) cout << N << " is emirp.\n"; // 如果 N 是質數且反轉後的數字不等於 N，且反轉後的數字是質數，輸出 "N is emirp."
        else cout << N << " is prime.\n"; // 如果 N 是質數，但反轉後的數字等於 N，或反轉後的數字不是質數，輸出 "N is prime."
    }
    return 0;
}

```

### 34. 2 the 9s 

```c++
#include <iostream>
using namespace std;
 
// 宣告函數 func，接受一個字串和計數器 count，並回傳 9 的次方數
int func(string s, int count){
    int temp = 0, total = 0; // 宣告變數 temp 和 total，temp 用來儲存目前位數的數字，total 用來儲存數字總和
    for (int i = 0; i < s.length(); i++){ // 以迴圈遍歷字串中的每個字元
        temp = s[i] - '0'; // 將字元轉為數字
        total += temp; // 加總數字
    }
    count++; // 次方數加一
    if (total == 9){ // 如果總和為 9，回傳次方數
        return count;
    }else if(total < 9){ // 如果總和小於 9，代表不是 9 的倍數，回傳 0
        return 0;
    }else{ // 如果總和大於 9，繼續呼叫 func 函數
        return func(to_string(total), count);
    }
}
int main(){
    int ans;
    string s;
    while (cin >> s){ // 不斷讀入字串
        if (s == "0") break; // 如果讀入的字串為 0，結束迴圈
        ans = func(s, 0); // 呼叫 func 函數，並將結果儲存在 ans 中
        if (ans == 0){ // 如果回傳值為 0，代表不是 9 的倍數
            cout << s << " is not a multiple of 9.\n";
        }else{ // 否則是 9 的倍數，印出次方數
            cout << s << " is a multiple of 9 and has 9-degree " << ans << ".\n";
        }
    }
}

```

> ### 35. GCD 
>

```c++
#include <iostream>
#include <algorithm>
using namespace std;
  
// 計算最大公因數
int GCD(int x, int y) {
    while ((x %= y) && (y %= x));
    return x + y;
}
  
int main() {
    int N, G;
    while (cin >> N && N) {
        G = 0;
        for (int i = 1; i < N; i++) {
            for (int j = i + 1; j <= N; j++) {
                // 對每一對數字，計算其最大公因數並加總
                G += GCD(i, j);
            }
        }
        cout << G << "\n";
    }
}

```

### 36. Largest Squares

```c++
#include <iostream>
#include <cstring>
#include <algorithm>
using namespace std;
 
int t, m, n, q, a[105][105], mx[105][105], x, y, ans;
char c;
 
int main() {
    memset(a, -1, sizeof(a)); // 初始化陣列 a 的元素為 -1
    cin >> t;
    while (t--){
        cin >> m >> n >> q;
        for (int i = 0; i < m; i++){
            for (int j = 0; j < n; j++){
                cin >> c;
                a[i][j] = (int)c; // 將字元轉換為 ASCII 碼儲存在陣列 a 中
                if (i == 0 || j == 0) mx[i][j] = 1; // 如果在邊界上，最大正方形邊長為 1
                else if (a[i][j] == a[i-1][j] && a[i][j] == a[i-1][j-1] && a[i][j] == a[i][j-1]){
                    // 如果四個相鄰的方格的值都相等，則最大正方形邊長為其上、左、左上三個位置最大正方形邊長的最小值加一
                    mx[i][j] = min({mx[i-1][j], mx[i-1][j-1], mx[i][j-1]})+1 ;
                }
                else mx[i][j] = 1; // 如果不符合上述條件，最大正方形邊長為 1
            }
        }
        cout << m << " " << n << " " << q << "\n";
        while (q--){
            cin >> x >> y;
            ans = 1;
            for (int i = 1; i <= 100; i++){
                if (x+i > m || y+i > n) break; // 如果正方形超出邊界，則不再擴展
                if (mx[x+i][y+i] >= ans+2) ans += 2; // 如果可擴展，最大正方形邊長加二
                else break; // 如果無法擴展，則停止擴展
            }
            cout << ans << "\n"; // 輸出最大正方形邊長
        }
    }
}
```

### 37. Satellites 

```c++
#include <iostream>
#include <iomanip>
#include <cmath>
using namespace std;
#define PI acos(0.0)*2.0 // 定義 PI 為 acos(0.0)*2.0
 
int main() {
    double r, s, a; // r 為地球半徑, s 為兩點距離, a 為兩點所在圓心角度數
    string unit; // 輸入角度單位
    double chord, arc; // chord 為弦長, arc 為弧長
    r = 6440.0; // 地球半徑為 6440 公里
    while (cin >> s >> a >> unit){
        if (unit == "min") a /= 60.0; // 若角度單位為分鐘，則換算為度數
        if (a > 180.0) a = 360.0 - a; // 若圓心角度數大於 180 度，則換算為小於 180 度的銳角
        chord = (r+s) * cos((90.0 - a/2.0)/ 180.0 * PI) * 2.0; // 計算弦長
        arc = 2.0 * PI * (r+s) * a / 360.0; // 計算弧長
        cout << fixed << setprecision(6) << arc << " " << chord << "\n"; // 輸出弧長和弦長，並保留小數點後 6 位
    }
    return 0;
}
```

> ### 38. Can You Solve It? 
>

```c++
#include <iostream>
using namespace std;

// 快速 I/O
static auto fast_io = []{
    ios::sync_with_stdio(false);
    cout.tie(nullptr);
    cin.tie(nullptr);
    return 0;
}();

int main()
{
    int t, x1, y1, x2, y2;
    int Case = 0;
    cin >> t;
    while (t--)
    {
        int cnt = 0;
        cin >> x1 >> y1 >> x2 >> y2;
        
        // 移動座標，計算移動次數
        while (x1) --x1, ++y1, --cnt;
        while (x2) --x2, ++y2, ++cnt;
        
        // 計算座標區間內的所有數字總和
        for (int i = y1 + 1; i <= y2; ++i) cnt += i;
        
        // 輸出結果
        cout << "Case " << ++Case << ": " << cnt << "\n";
    }
}
```

### 39. Fourth Point!! 

```c++
#include <iostream>
#include <iomanip>
using namespace std;
 
int main() {
    double x[4], y[4]; // 宣告四個點的 x 和 y 座標
    double x1, y1, x2, y2, x3, y3; // 宣告三個點的 x 和 y 座標
    while (cin >> x[0] >> y[0] >> x[1] >> y[1] >> x[2] >> y[2] >> x[3] >> y[3]){ // 逐一讀入四個點的座標
        if (x[1] == x[2] && y[1] == y[2]){ // 判斷哪個點是落在直線上的點
            x1 = x[0]; y1 = y[0]; // 第一個點是另一個點
            x2 = x[1]; y2 = y[1]; // 直線上的第一個點
            x3 = x[3]; y3 = y[3]; // 直線上的第二個點
        } else if (x[0] == x[2] && y[0] == y[2]){
            x1 = x[1]; y1 = y[1];
            x2 = x[0]; y2 = y[0];
            x3 = x[3]; y3 = y[3];
        } else if (x[0] == x[3] && y[0] == y[3]){
            x1 = x[1]; y1 = y[1];
            x2 = x[0]; y2 = y[0];
            x3 = x[2]; y3 = y[2];
        } else if (x[1] == x[3] && y[1] == y[3]){
            x1 = x[0]; y1 = y[0];
            x2 = x[1]; y2 = y[1];
            x3 = x[2]; y3 = y[2];
        }
        cout << fixed << setprecision(3)
        << x3 + x1 - x2 << " " << y3 + y1 - y2 << "\n"; // 輸出第四個點的座標
    }
    return 0;
}
```

### 40. A mid-summer nights dream

```c++
#include <iostream>
#include <algorithm>
#include <map>
using namespace std;
 
int main() {
    int n;
    while (cin >> n){
        int a[n];
        for (int i = 0; i < n; i++){
            cin >> a[i];
        }
        sort(a, a+n); // 排序
        int mid1 = a[(n-1)/2]; // 取得中位數1
        int mid2 = a[n/2]; // 取得中位數2
        int ans = 0;
        for (int i = 0; i < n; i++){
            if (a[i] == mid1 || a[i] == mid2) ans++; // 計算中位數出現次數
        }
        cout << mid1 << " " << ans << " " << mid2 - mid1 + 1 << "\n"; // 輸出結果
    }
    return 0;
}
```

### 41. Tell me the frequencies!

```c++
#include <iostream>
#include <algorithm>
using namespace std;
#define pii pair<int,int>

// 定義一個比較函數，根據 pair 的第一個元素升序排列，若第一個元素相同，則根據第二個元素降序排列
bool cmp(pii a, pii b){
    if (a.first != b.first) return a.first < b.first;
    else return a.second > b.second;
}

int main() {
    // 關閉同步流，加速輸入和輸出
    ios_base::sync_with_stdio(0);
    cin.tie(0);
    string s;
    while (getline(cin, s)) { // 按行讀入字符串
        pii a[256]; // 用一個 pair 數組存儲字符出現次數和字符的 ASCII 編碼
        for (int i = 0; i < 256; i++) {
            a[i] = {0, i}; // 初值設置為 0 和 i，表示字符出現次數為 0，字符編碼為 i
        }
        for (int i = 0; i < s.size(); i++) { // 統計字符出現次數
            a[(int)s[i]].first++; // 記得將字符轉換為 ASCII 編碼
        }
        sort(a, a+256, cmp); // 排序
        for (auto i: a){ // 遍歷 pair 數組
            if (i.first > 0) cout << i.second << " " << i.first << "\n"; // 輸出字符編碼和出現次數，只有當出現次數大於 0 時才輸出
        }
        cout << "\n"; // 每行結束後輸出一個空行
    }
    return 0;
}
```

> ### 42. Train Swapping 
>

```c++
#include <iostream>
#include <algorithm>
using namespace std;
 
int main() {
    ios_base::sync_with_stdio(0); //加速 cin/cout 輸入輸出速度
    cin.tie(0); //加速 cin/cout 輸入輸出速度
    int T, N;
    cin >> T; //讀取測資組數
    while (T--){
        cin >> N; //讀取火車車廂數量
        int a[N];
        for (int i = 0; i < N; i++){
            cin >> a[i]; //讀取每節火車車廂的編號
        }
        int cnt = 0; //計算交換次數
        for (int i = 0; i < N-1; i++){
            for (int j = i+1; j < N; j++){
                if (a[i] > a[j]){ //若前面的編號大於後面的編號
                    swap(a[i], a[j]); //則交換位置
                    cnt++; //計算交換次數
                }
            }
        }
        cout << "Optimal train swapping takes " << cnt << " swaps.\n"; //輸出交換次數
    }
    return 0;
}
```

### 43. Hardwood species 

```c++
#include <iostream>
#include <iomanip>
#include <map>
using namespace std;
 
int main() {
    ios_base::sync_with_stdio(0);
    cin.tie(0);
    int n;
    string s;
    cin >> n; // 讀入測資組數
    getline(cin, s); // 清空緩衝區
    getline(cin, s); // 讀入空白行
    while (n--){
        map <string, int> mp; // 使用 map 儲存字串與出現次數
        int sum = 0; // 總行數
        while (getline(cin, s) && s != ""){ // 讀入字串直到遇到空白行
            mp[s]++; // 更新該字串出現次數
            sum++; // 更新總行數
        }
        for (auto i: mp){ // 針對每一個字串與出現次數做處理
            cout << i.first << " " << // 輸出字串
            fixed << setprecision(4) << (double)i.second / sum * 100 << "\n"; // 輸出出現機率
        }
        cout << "\n"; // 每一筆測資之間需要多輸出一個空白行
    }
    return 0;
}
```

> ### 44. Minesweeper
>

```c++
#include <iostream>
#include <cstring> // 使用 memset
using namespace std;
char a[105][105]; // 地雷區
int b[105][105]; // 記錄每個位置周圍地雷的數量
int dx[] = {1, -1, 0, 0, -1, 1, -1, 1}; // 方向向量
int dy[] = {0, 0, 1, -1, 1, 1, -1, -1};
 
int main() {
    int n, m, Case = 1;
    string s;
    while (cin >> n >> m){
        if (n == 0 && m == 0) break;
        for (int i = 0; i < n; i++){
            cin >> s;
            for (int j = 0; j < m; j++){
                a[i][j] = s[j];
            }
        }
        memset(b, 0, sizeof(b)); // 初始化 b 陣列
        for (int i = 0; i < n; i++){
            for (int j = 0; j < m; j++){
                if (a[i][j] == '*'){ // 如果這格是地雷
                    b[i][j] = -1; // 設為 -1
                } else {
                    for (int k = 0; k < 8; k++){ // 搜尋八個方向
                        int x = i + dx[k];
                        int y = j + dy[k];
                        if (x >= 0 && x < n && y >= 0 && y < m && a[x][y] == '*')
                            b[i][j]++; // 如果是地雷就記錄
                    }
                }
            }
        }
        if (Case > 1) cout << "\n"; // 每個測資中間輸出空行
        cout << "Field #" << Case++ << ":\n";
        for (int i = 0; i < n; i++){
            for (int j = 0; j < m; j++){
                if (b[i][j] == -1) cout << '*';
                else cout << b[i][j];
            }
            cout << "\n";
        }
    }
    return 0;
}
```

> ### 45. Die Game 
>

```c++
#include <iostream>
#include <map>
using namespace std;
 
int main() {
    int n;
    string s;
    while (cin >> n){
        if (n == 0) break;
        // 建立方塊的初始狀態
        map <string, int> mp;
        mp["top"] = 1;
        mp["north"] = 2;
        mp["west"] = 3;
        mp["east"] = 4;
        mp["south"] = 5;
        mp["bottom"] = 6;
 
        while (n--){
            cin >> s;
            // 根據指令來轉動方塊
            if (s == "east"){
                int tmp = mp["east"];
                mp["east"] = mp["top"];
                mp["top"] = mp["west"];
                mp["west"] = mp["bottom"];
                mp["bottom"] = tmp;
            }
            if (s == "south"){
                int tmp = mp["south"];
                mp["south"] = mp["top"];
                mp["top"] = mp["north"];
                mp["north"] = mp["bottom"];
                mp["bottom"] = tmp;
            }
            if (s == "west"){
                int tmp = mp["west"];
                mp["west"] = mp["top"];
                mp["top"] = mp["east"];
                mp["east"] = mp["bottom"];
                mp["bottom"] = tmp;
            }
            if (s == "north"){
                int tmp = mp["north"];
                mp["north"] = mp["top"];
                mp["top"] = mp["south"];
                mp["south"] = mp["bottom"];
                mp["bottom"] = tmp;
            }
        }
        // 輸出旋轉後上面的數字
        cout << mp["top"] << "\n";
    }
    return 0;
}
```

### 46. Eb Alto Saxophone Player 

```c++
#include <iostream>
#include <map>
#include <vector>
using namespace std;

int main() {
    // 創建映射表 mp，將 char 類型映射到 vector<int> 類型
    map <char, vector<int> > mp;
    // 設置映射表中每個 char 類型對應的 vector<int>
    mp['c'] = {0, 0, 1, 1, 1, 0, 0, 1, 1, 1, 1};// 將音符 'c' 的編碼存入 map
    mp['d'] = {0, 0, 1, 1, 1, 0, 0, 1, 1, 1, 0};// 將音符 'd' 的編碼存入 map
    mp['e'] = {0, 0, 1, 1, 1, 0, 0, 1, 1, 0, 0};// 將音符 'e' 的編碼存入 map
    mp['f'] = {0, 0, 1, 1, 1, 0, 0, 1, 0, 0, 0};// 將音符 'f' 的編碼存入 map
    mp['g'] = {0, 0, 1, 1, 1, 0, 0, 0, 0, 0, 0};// 將音符 'g' 的編碼存入 map
    mp['a'] = {0, 0, 1, 1, 0, 0, 0, 0, 0, 0, 0};// 將音符 'a' 的編碼存入 map
    mp['b'] = {0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 0};// 將音符 'b' 的編碼存入 map
    mp['C'] = {0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0};// 將音符 'C' 的編碼存入 map
    mp['D'] = {0, 1, 1, 1, 1, 0, 0, 1, 1, 1, 0};// 將音符 'D' 的編碼存入 map
    mp['E'] = {0, 1, 1, 1, 1, 0, 0, 1, 1, 0, 0};// 將音符 'E' 的編碼存入 map
    mp['F'] = {0, 1, 1, 1, 1, 0, 0, 1, 0, 0, 0};// 將音符 'F' 的編碼存入 map
    mp['G'] = {0, 1, 1, 1, 1, 0, 0, 0, 0, 0, 0};// 將音符 'G' 的編碼存入 map
    mp['A'] = {0, 1, 1, 1, 0, 0, 0, 0, 0, 0, 0};// 將音符 'A' 的編碼存入 map
    mp['B'] = {0, 1, 1, 0, 0, 0, 0, 0, 0, 0, 0};// 將音符 'B' 的編碼存入 map
     
    int t; //宣告整數 t
    string s; //宣告字串 s
    cin >> t; //輸入 t
    getline(cin, s); //清除輸入緩衝區
    while (t--){ //重複執行 t 次以下程式碼
        getline(cin, s); //讀入字串 s
        int cnt[11] = {0}; //宣告整數陣列 cnt，全部元素初始值為 0
        int a[11] = {0}; //宣告整數陣列 a，表示目前各個音符的狀態，全部元素初始值為 0
        for (int i = 0; i < s.size(); i++){ //從頭到尾讀入字串 s 中每個音符
            for (int j = 1; j <= 10; j++){ // 對於每個音高，檢查它在目前的時間點是否要被演奏
                if (mp[s[i]][j]){ // 若這個音高要被演奏
                    if (a[j]) continue; // 若這個音高目前正在演奏中，則不做事
                    else { // 若這個音高目前還沒有被演奏
                        a[j] = 1; // 設定為正在演奏中
                        cnt[j]++; // 該音高出現次數加一
                    }
                } else { // 若這個音高不用被演奏
                    a[j] = 0; // 設定為沒有被演奏
                }
            }
        }
        // 輸出每個音高出現的次數
        for (int i = 1; i <= 10; i++){
            cout << cnt[i] << " "; 
        }
        cout << "\n";
    }
    return 0;
}
```

### 47. Mutant Flatworld Explorers 

```c++
#include <iostream>
#include <map>
using namespace std;

int a[55][55]; // a[i][j] 紀錄 (i,j) 位置是否有機器人掉下去
int dx[] = {0, 1, 0, -1}; // 四個方向的 row offset，N, E, S, W
int dy[] = {1, 0, -1, 0}; // 四個方向的 col offset

int main() {
    int row, col, R, C, D, nR, nC;
    char d;
    bool lost = false;
    string s;
    map <char, int> mp1; // 轉換方向的 map，char -> int
    map <int, char> mp2; // 轉換方向的 map，int -> char
    mp1['N'] = 0; mp2[0] = 'N'; // N: 0, E: 1, S: 2, W: 3
    mp1['E'] = 1; mp2[1] = 'E';
    mp1['S'] = 2; mp2[2] = 'S';
    mp1['W'] = 3; mp2[3] = 'W';

    cin >> row >> col; // 讀入地圖大小
    while (cin >> R >> C >> d >> s){ // 讀入機器人起始位置和指令
        D = mp1[d]; // 記錄機器人現在朝向
        lost = false; // 記錄機器人是否掉下去
        for (int i = 0; i < s.size(); i++){ // 執行每一個指令
            if (s[i] == 'F'){ // 向前一步
                nR = R + dx[D]; // 計算新的 row 座標
                nC = C + dy[D]; // 計算新的 col 座標
                if (nR >= 0 && nR <= row && nC >= 0 && nC <= col){ // 判斷是否超出地圖範圍
                    R = nR;
                    C = nC;
                } else {
                    if (a[R][C] == 1){ // 如果這個機器人已經掉下去了
                        continue; // 忽略這個指令
                    } else {
                        cout << R << " " << C << " " << mp2[D] << " LOST\n"; // 這個機器人掉下去了
                        lost = true;
                        a[R][C] = 1; // 標記這個位置
                        break;
                    }
                }
            } else if (s[i] == 'R'){ // 右轉 90 度
                D = (D + 1) % 4; // 現在面向的方向往右轉 90 度
            } else { // 左轉 90 度
                D = (D - 1 + 4) % 4; // 現在面向的方向往左轉 90 度
            }
        }
        if (!lost) cout << R << " " << C << " " << mp2[D] << "\n"; //未掉落
    }
    return 0;
}
```

### 48. Cola

```c++
#include <iostream>
using namespace std;
 
int main() {
    int N;//宣告變數 N
    while (cin >> N){ //當讀入一個數字 N 時
        int ans = N;//初始答案為 N
        while (N >= 3){//當 N 大於等於 3 時
            ans += N / 3;//將 N/3 加到答案中
            N = N / 3 + N % 3;//將 N 更新為 N/3 加上 N 除以 3 的餘數
        }
        ans += (N == 2); //如果 N 為 2 則答案加 1
        cout << ans << "\n"; //輸出答案
    }
    return 0;
}
```

