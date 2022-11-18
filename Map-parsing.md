![image](https://user-images.githubusercontent.com/83959536/201032806-5dbd0638-5d33-462b-8c7a-48fa30fc77d9.png)

```
//test
#include <stdio.h>
static void	print_map(t_map_info *map_info)
{
	size_t	i = 0;
	size_t	j = 0;

	while (map_info->map[i])
	{
		j = 0;
		while (map_info->map[i][j])
		{
			write(1, &map_info->map[i][j], 1);
			j++;
		}
		write(1, "\n", 1);
		i++;
	}
}

```