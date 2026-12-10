```html:techepub.html
模块一：PBR 材质深度调优( 核心中的核心 )
// ------- 清澈玻璃
new THREE.MeshPhysicalMaterial({
  color: oxffffff,
  transmission: 1.0,	  // 核心： 1.0完全透光
  ior: 1.5,	// 玻璃标准折射率
  thickness: 0.5, // 物体厚度，影响折射扭曲程度
  roughness: 0.0, // 0.0清澈， 0.5磨砂
  metalness: 0.0,
  envMap: cubeTexture, // 必须，否则玻璃发黑
  envMapIntensity: 1.0
});
// ------- 钻石/宝石
newTHREE.MeshPhysicalMaterial({
  color: 0xffffff,
  transmission: 1.0,
  ior: 2.4, // 钻石折射率
  thickness: 1.0,
  roughness: 0.0,
  dispersion: 0.05,  // 色散：模拟彩虹光
  envMap: cubeTexture
});
// ------- 不锈钢、镀铬、金
new THREE.MeshStandardMaterial({
  color: 0xffffff,
  metalness: 1.0,  // 核心：必须是1.0
  roughness: 0.1,  // 越低越亮， 0.0是镜子
  envMap: cubeTexture,  // 关键： 没有这个，金属是黑色
  envMapIntensity: 1.5  // 增强反射亮度
});
// ------- 汽车、钢琴漆
new THREE.MeshStandardMaterial({
  color: 0xff0000,
  metalness: 0.0,
  roughness: 0.5,
  clearcoat: 1.0, // 核心：清漆层
  clearcoatIntensity: 0.0  // 清漆层光滑度 
});
// ------- 霓虹灯、魔法效果
new THREE.MeshStandardMaterial({
  color: 0x000000,
  emissive: 0xff00ff,  //发光颜色
  emissiveIntensity: 2.0,  // 核心： > 1.0 才能触发 Bloom
});

```
