## Exercise

### API

```
{
	data: [
		{
			id: 0
			choice: true,
			question: 'question1',
			A: '1',
			B: '2',
			C: '3',
			D: '4',
			answer: 'A'
		},
		{
			id: 1
			choice: false,
			question: 'question2'
		}
	]
}
```

### Sequence adjustment

```
{
	index1: 0
	index2: 1
}
```

**index1表示改动的索引，index2表示移动后的索引**

**id是不变的，用于唯一确定一道题**