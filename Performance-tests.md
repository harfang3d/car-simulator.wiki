_screenshots will always read a lesser framerate value, due to the capture process_
_everything was done on the same configuration, same driver, same application, same conditions, no other app in the background_

# Hardware/Software specifications

- Windows 10 64bits
- GeForce GTX 1080, Driver 516.40
- Intel(R) Xeon(R) CPU E5-2678 v3 @ 2.50GHz
- Rendering window 1280 x 720 x MSAA 4x

# 3D model specifications
 - 40000 triangles (car body)
 - 4 x 2000 triangles (4 wheels)

# Reference renders

## 5 materials car model
 - 3 x 3 textures (2k, 4k / albedo, orm, normal)
 - body, parts, interior, front grid, glasses

1 linear light, PSSM shadow maps (1024x1024). No pointlight/no spotlight.

- Interior view : 760fps
- Exterior view : 1110fps

![image](https://user-images.githubusercontent.com/6149095/195444592-07b6e865-a5cc-48f7-8985-f2fbaf7972f8.png)<br>
![image](https://user-images.githubusercontent.com/6149095/195444783-6da5b719-da74-4ca4-81ff-8831da0c4e05.png)

# "No main light" renders

Main linear light is disabled. No direct source light. IBL only.

- Interior view : 900fps
- Exterior view : 1550fps

![image](https://user-images.githubusercontent.com/6149095/195445294-5632d54e-a021-43a5-88ba-8e3b4c8d0ddd.png)<br>
![image](https://user-images.githubusercontent.com/6149095/195445381-bc67752c-22fb-443c-b236-16acc4527848.png)

# "No main light" + "Stripped PBR shader" renders

Main linear light is disabled. No direct source light. IBL only.<br>
PBR shader was stripped, [[all the code processing the direct lights was disabled]].

- Interior view : 1550fps
- Exterior view : 1550fps

![image](https://user-images.githubusercontent.com/6149095/195446139-686fc016-5ba2-4006-9ae9-2c22b03d3f73.png)<br>
![image](https://user-images.githubusercontent.com/6149095/195446301-6641f210-cbfa-4bd1-b187-5fbb0f83a0fb.png)

## 2 materials car model
 - 1 x 3 textures (4k / albedo, orm, normal)
 - body, glasses

1 linear light, PSSM shadow maps (1024x1024). No pointlight/no spotlight.

- Interior view : 940fps
- Exterior view : 1280fps

![image](https://user-images.githubusercontent.com/6149095/195847483-525bde46-7cce-4f33-8ff7-113c0daf4e05.png)
![image](https://user-images.githubusercontent.com/6149095/195847605-4d00a423-cb2a-4d61-a6a9-fe0fda473c00.png)

# "No main light" renders

Main linear light is disabled. No direct source light. IBL only.

- Interior view : 1050fps
- Exterior view : 1550fps

![image](https://user-images.githubusercontent.com/6149095/195848456-2bbff966-c2a7-46fd-9b8d-077391e80199.png)
![image](https://user-images.githubusercontent.com/6149095/195848648-8432a0fa-e563-4135-a78c-05aa20e3f12d.png)

# "No main light" + "Stripped PBR shader" renders

Main linear light is disabled. No direct source light. IBL only.<br>
PBR shader was stripped, [[all the code processing the direct lights was disabled]].

- Interior view : 1680fps
- Exterior view : 1680fps

![image](https://user-images.githubusercontent.com/6149095/195850459-31261437-1259-4e15-8228-301abd408251.png)
![image](https://user-images.githubusercontent.com/6149095/195850538-faac5db0-10d8-429e-b016-8f3def90843f.png)




