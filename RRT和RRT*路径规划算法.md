# RRT算法  
## RRT伪代码  
```  
function RRT(qinit, K dq)                             // 根节点qinit  
    T.init(qinit);                                // 初始化起始点  
    for k = 1 to K  
        qrand = Sample();  // 随机生成一个点  
        qnearest = Nearest(T, qrand);             // 在T的节点中找一个距离qrand最近的节点--qnearest  
        if Distance(qnearest, qgoal) < Threshold  // 如果最近点距离目标点很近(距离小于阈值)，认为成功  
            return true;    
        qnew = Extend(qnearest, qrand, dq);       // 连接qnearest和qrand，在连线上选取一点qnew(qnew距离qnearest的距离为dq)  
        if qnew != NULL                           // 如果qnew不为空，将qnew添加到树中(T)  
            T.AddNode(qnew);  
    return false;  

function Sample()  
    p = Random(0, 1.0);  
    if 0 < p < Prob  
        return qgoal;  
    else if Prob < p < 1.0  
        return RandomNode();
```  
## 归纳RRT算法步骤  
1. 初始化随机树，初始化的随机树只包含一个节点即根节点--qinit  
1. 随机产生一个采样点--qrand  
1. 遍历树T，从中找到一个距离采样点qrand最近的点--qnearest  
1. 通过扩展函数Extend，从qnearest向qrand扩展一段距离dq，得到一个新的节点--qnew  
1. 检查，如果qnew与障碍物有碰撞，函数Extend返回NULL，则放弃这次生长；否则将新节点qnew加入到随机树T中  
1. 判断，如果最近点与目标点距离非常近(距离小于设定阈值)，随机树到达了目标点  
**  
&emsp;&emsp; 为了加快随机树到达目标点的速度，简单的改进方法是：在随机树每次的生长过程中，根据随机概率来决定qrand是目标点还是随机点。在函数Sample中设定参数Prob，每次得到一个介于0和1.0的随机值，当0 < p < Prob时，随机树朝目标点生长；当Prob < p < 1.0时，随机树朝一个随机方向生长。  
****  
## RRT*算法  

