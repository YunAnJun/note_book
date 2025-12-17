#git 

merge和rebase都是git上的两个分支融合手段，但是二者之间有一点区别。记录一下多看看。

## branch A上merge branch B

1. 融合分支的结果在branch A上
2. 如果branch A为branch B的祖先，那么执行fast-forward merge，branch A直接与branch B等价
3. 如果branch A不是branch B的祖先，并且当前两个提交内容不一样，那么会在branch A上生成一个merge commit记录这次合并。



## branch A上rebase branch B
1. 融合分支的结果在branch A上
2. 会基于branch B更改branch A的提交历史，使branch B成为branch A的祖先