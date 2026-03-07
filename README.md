CSV → 3D pipeline bridge. Your pixel coordinates (x, y) in image space are normalized to the -1..1 range the renderer expects:
vertex.x = (x / width) _ 2 - 1
vertex.y = -((y / height) _ 2 - 1) // Y is flipped — canvas goes down
vertex.z = 0 // flat plane, rotated into 3D
Then your exact original functions — rotate_xz → translate_z → project → screen — do the rest. The flat point cloud rotates in XZ giving it a natural perspective sweep.
Features:

Paste any CSV with file, width, height, x, y, class columns → press LOAD
Press DEMO to instantly test with your sample data
Image tabs — switch between Demo1.JPG, school.JPG, etc.
Class legend — click to toggle individual classes on/off, each gets its own phosphor color
Controls — rotation on/off, speed, depth (Z distance), point size, and optional class-connection lines
