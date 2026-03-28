From Bohemia Interactive Community

**Material with high quality Normal map and specular map, per pixel specularity**

```
specular[] = {0.5,0.5,0.5,0};
specularPower = 10;
PixelShaderID = "NormalMapSpecularMap";
VertexShaderID = "NormalMap";
class Stage1
{
  texture="temp\NormalMap\normmap_NOHQ.tga";
  uvSource="tex";
};
class Stage2
{
  texture="temp\NormalMap\specmap_SM.tga";
  uvSource="tex";
};
```

Retrieved from "<https://community.bistudio.com/wiki?title=Material_-_Normal_map_HQ_specular&oldid=227529>"