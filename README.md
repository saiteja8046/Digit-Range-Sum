N, low, high = map(int, input().split())
print(sum(int(d) for d in str(N) if low <= int(d) <= high))