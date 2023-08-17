#include <iostream>
using namespace std;

static int g_index = 1;

int arr[10] = { 0, 1, 2, 3, 4, 5, 6, 7, 8, 9 };
int n = 7;
int r = 5;
int order[5];

1. loop
void printline(int pos, int val)
{
	for (int now = pos; now < n; now++, val++)
	{
		order[now] = val;
	}

	printf("%3d : ", g_index++);
	for (long cnt = 0; cnt < r; cnt++)
	{
		printf("%d ", order[cnt]);
	}
	printf("\n");
}
int main()
{
	int val = 0;
	int pos = 0;
	while (true)
	{
        printline(pos, val);

		bool bComplition = true;
		for (long toPos = r - 1; toPos >= 0; toPos--)
		{
			// order[pos]가 각 pos별 last arr(element)인지
			int limitArrByPos = n - r + toPos; //(n - 1) - (r - pos - 1)
			if (order[toPos] < limitArrByPos)
			{
				pos = toPos;
				val = order[toPos] + 1;
				bComplition = false;
				break;
			}
		}
		if (bComplition)
			break;
	}
}

2. recursion
void combination(int now, int pos)
{
	if (now == r)
	{
		printf("%3d : ", g_index++);
		for (int i = 0; i < r; i++)
		{
			cout << arr[order[i]] << " ";
		}
		cout << endl;

		return;
	}

	for (int idx = pos; idx < n; idx++)
	{
		order[now] = idx;
		combination(now + 1, idx + 1);
	}
}
int main()
{
	combination(0, 0);
}

3. recursion
void printline()
{
	printf("%3d : ", g_index++);
	for (long cnt = 0; cnt < r; cnt++)
	{
		printf("%d ", order[cnt]);
	}
	printf("\n");
}

void combination(int now, int pos)
{
	order[pos] = now;

	// pos가 끝인지
	if (pos == r - 1)
	{
		printline();

		for (long toPos = pos; toPos >= 0; toPos--)
		{
			// order[pos]가 각 pos별 last arr(element)인지
			int limitArrByPos = n - r + toPos; //(n - 1) - (r - pos - 1)
			if (order[toPos] < limitArrByPos)
			{
				combination(order[toPos] + 1, toPos);
				break;
			}
		}
		return;
	}
	else
	{
		combination(now + 1, pos + 1);
	}
}
int main()
{
	combination(0, 0);
}