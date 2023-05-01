# **费马小定理**
1. a与p互素；互相不含因子；                                     
2. a可表示为<img src="https://user-images.githubusercontent.com/30803543/235299911-9176a6bd-bb50-4432-8fd3-3646df9de8b3.png" width="100" height="20">, 1. <img src="https://user-images.githubusercontent.com/30803543/235305488-7091155b-6fe0-499b-9f3e-c18c0b56fc9b.png" width="100" height="20">
的值只由x决定，所以只考虑小于p的整数即可;                       
3. 模p后，取值范围0～p-1;             
4. 因为p与a互素，不能取到0，所以取值范围1～p-1;        
5. 0次幂等于1，从0到p-1次幂是p个数，超出取值范围p-1，所以必然存在一个点出现2次；             
6. 假定这个点第一次出现是m次幂，第二次出现是m+n次幂，因为出现两次，  
 

    > <img src="https://user-images.githubusercontent.com/30803543/235305661-acbc8892-cd97-4c2c-a3ff-38383c19d07c.png" width="300" height="140">


 因为模1出现相同位置，
 因为是模p同余类，在m次幂之后又经过n次幂回到m同余的点；


  <img src="https://user-images.githubusercontent.com/30803543/235305737-fcd7f8f2-34c8-45fd-8688-ca60d6d5ad0b.png" width="720" height="20">


 if m + n >= p - 1，m + n - (p-1) 的幂次方也等于![image](https://user-images.githubusercontent.com/30803543/235307496-bb69bc8a-3364-46df-b2c4-8da43b1cfaf6.png);
 
![image](https://user-images.githubusercontent.com/30803543/235307504-35a1bda1-6b2c-4300-a750-da03a234406e.png)
必然小于m；
同理，m-（m+n-(p-1)）模p也等于1；

![image](https://user-images.githubusercontent.com/30803543/235307283-27043df2-ee30-4bc1-acd3-48ebdf085dce.png)


依此类推，最终m和n 最大公约数 k的位置也是单位；
所以：
![image](https://user-images.githubusercontent.com/30803543/235307304-daade15a-a8af-405b-b0ea-c67ffa823e3b.png)


# 

**推论0**:元素与逆元在周期内对称；
**推论1**: 其他等于1的位置，只可能出现在p-1的等分点处；

**推论2**:模p同余类群是循环群.     
**推论3**:最小循环周期内的元素都不相同.
**推论4**:p-1的位置，必然是更小周期的整数倍，因为必然和p-1内的某个数字相同，所以必然包含一个周期。
让数系自洽，必然要求基本规律。if and only if

## Note
* 结合律
交换律
循环
order  素数阶群的order是p-1，当出现降阶的情况，减少的阶数必然是不能被其他元素二元表示的部分，例如高阶的部分。

* 循环群的生成元，在循环过程中，是一次p-1的二元数加法群关系：
                   0，1，2，3，4 ... p-1

* 增量和绝对量的相互转换操作，divide/slide operation

* 二元关系是基本的关系。

* 幂次函数有限域是单调递增的置换变换。

* 如果是满阶，p-1次幂必然是1，利用鸽巢原理。
* 如果不是满阶，必然是高次幂消除，如果是低次幂，会影响高次幂，因为高次幂可以由低次幂表示；高次幂不影响低次幂，因为高次幂不能表示低次幂；

* 两种表示：1.索引单调递增表示；2.结果置换表示；如果最高次幂的逆元是次高次幂，可以完美降order，不影响order低序部分；但是这种情况只有单位元的独点子集；

* 必须有单位元e，否则就和有限域鸽巢原理矛盾；

# 欧拉函数
 表示的是小于等于 n 和 n 互质的数的个。
 # 对称与循环



# 复数与共轭














































































































































































































































































































































