# Mein-Riesenstiefel-
// lib/main.dart
import 'dart:async';
import 'dart:io';
import 'dart:math';

import 'package:cloud_firestore/cloud_firestore.dart';
import 'package:firebase_core/firebase_core.dart';
import 'package:firebase_storage/firebase_storage.dart';
import 'package:flutter/foundation.dart';
import 'package:flutter/material.dart';
import 'package:geolocator/geolocator.dart';
import 'package:image_picker/image_picker.dart';
import 'package:permission_handler/permission_handler.dart';

// --- CHANGE: put your Rathaus coordinates here ---
const double RATHAUS_LAT = 51.121646666962;
const double RATHAUS_LON = 13.121400715765;

void main() async {
  WidgetsFlutterBinding.ensureInitialized();
  await Firebase.initializeApp();
  runApp(const StiefelQuestApp());
}

class StiefelQuestApp extends StatelessWidget {
  const StiefelQuestApp({super.key});
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'StiefelQuest Döbeln',
      theme: ThemeData(
        brightness: Brightness.dark,
        primarySwatch: Colors.blueGrey,
        useMaterial3: true,
      ),
      home: const MainScreen(),
      debugShowCheckedModeBanner: false,
    );
  }
}

class MainScreen extends StatefulWidget {
  const MainScreen({super.key});
  @override
  State<MainScreen> createState() => _MainScreenState();
}

class _MainScreenState extends State<MainScreen> {
  double _distanceMeters = -1;
  StreamSubscription<Position>? _posSub;

  @override
  void initState() {
    super.initState();
    _ensureLocationPermission();
    _startPositionStream();
  }

  Future<void> _ensureLocationPermission() async {
    if (!await Permission.location.isGranted) {
      await Permission.location.request();
    }
  }

  void _startPositionStream() async {
    bool serviceEnabled = await Geolocator.isLocationServiceEnabled();
    if (!serviceEnabled) return;
    LocationSettings settings = const LocationSettings(accuracy: LocationAccuracy.best, distanceFilter: 5);
    _posSub = Geolocator.getPositionStream(locationSettings: settings).listen((pos) {
      double distance = Geolocator.distanceBetween(pos.latitude, pos.longitude, RATHAUS_LAT, RATHAUS_LON);
      setState(() => _distanceMeters = distance);
    });
    // One-time get
    try {
      Position p = await Geolocator.getCurrentPosition();
      double d = Geolocator.distanceBetween(p.latitude, p.longitude, RATHAUS_LAT, RATHAUS_LON);
      setState(() => _distanceMeters = d);
    } catch (e) {
      // ignore
    }
  }

  @override
  void dispose() {
    _posSub?.cancel();
    super.dispose();
  }

  Widget distanceWidget() {
    if (_distanceMeters < 0) {
      return const Text("Standort wird ermittelt...");
    }
    String friendly;
    if (_distanceMeters >= 1000) {
      friendly = (_distanceMeters / 1000).toStringAsFixed(2) + " km";
    } else {
      friendly = _distanceMeters.toStringAsFixed(0) + " m";
    }
    return Column(
      children: [
        Text("Entfernung zum Rathaus Döbeln", style: Theme.of(context).textTheme.bodyLarge),
        const SizedBox(height: 4),
        Text(friendly, style: Theme.of(context).textTheme.headlineMedium),
      ],
    );
  }

  int _currentIndex = 0;
  final List<Widget> _pages = [];

  @override
  Widget build(BuildContext context) {
    _pages.clear();
    _pages.addAll([
      HomeTab(distanceWidget: distanceWidget(), onTakePhoto: _takePhoto),
      GalleryTab(),
      GameTab(),
      RiesenstiefelInfoTab(),
    ]);

    return Scaffold(
      appBar: AppBar(title: const Text("StiefelQuest Döbeln")),
      body: _pages[_currentIndex],
      bottomNavigationBar: BottomNavigationBar(
        currentIndex: _currentIndex,
        type: BottomNavigationBarType.fixed,
        onTap: (i) => setState(() => _currentIndex = i),
        items: const [
          BottomNavigationBarItem(icon: Icon(Icons.explore), label: "Home"),
          BottomNavigationBarItem(icon: Icon(Icons.photo_library), label: "Galerie"),
          BottomNavigationBarItem(icon: Icon(Icons.sports_kabaddi), label: "Spiel"),
          BottomNavigationBarItem(icon: Icon(Icons.info), label: "Riesenstiefel"),
        ],
      ),
      floatingActionButton: _currentIndex == 1 ? FloatingActionButton(
        child: const Icon(Icons.add_a_photo),
        onPressed: _takePhoto,
      ) : null,
    );
  }

  Future<void> _takePhoto() async {
    final picker = ImagePicker();
    final permissionCamera = await Permission.camera.request();
    if (!permissionCamera.isGranted) {
      ScaffoldMessenger.of(context).showSnackBar(const SnackBar(content: Text("Kamera-Permission benötigt")));
      return;
    }
    final XFile? photo = await picker.pickImage(source: ImageSource.camera, imageQuality: 75);
    if (photo == null) return;
    await _uploadPhoto(File(photo.path));
  }

  Future<void> _uploadPhoto(File file) async {
    try {
      final filename = "uploads/${DateTime.now().millisecondsSinceEpoch}.jpg";
      final ref = FirebaseStorage.instance.ref().child(filename);
      await ref.putFile(file);
      final url = await ref.getDownloadURL();
      await FirebaseFirestore.instance.collection('photos').add({
        'url': url,
        'timestamp': FieldValue.serverTimestamp(),
      });
      ScaffoldMessenger.of(context).showSnackBar(const SnackBar(content: Text("Foto hochgeladen!")));
    } catch (e) {
      if (kDebugMode) print("Upload error: $e");
      ScaffoldMessenger.of(context).showSnackBar(const SnackBar(content: Text("Upload fehlgeschlagen")));
    }
  }
}

class HomeTab extends StatelessWidget {
  final Widget distanceWidget;
  final VoidCallback onTakePhoto;
  const HomeTab({super.key, required this.distanceWidget, required this.onTakePhoto});
  @override
  Widget build(BuildContext context) {
    return SafeArea(
      child: Container(
        padding: const EdgeInsets.all(18),
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.center,
          children: [
            const SizedBox(height: 8),
            distanceWidget,
            const SizedBox(height: 24),
            ElevatedButton.icon(
              icon: const Icon(Icons.camera_alt),
              label: const Text("Foto machen & teilen"),
              onPressed: onTakePhoto,
              style: ElevatedButton.styleFrom(minimumSize: const Size.fromHeight(48)),
            ),
            const SizedBox(height: 16),
            const Text("Mach coole Shots in Döbeln — zeig uns dein Stiefelstyle!", textAlign: TextAlign.center),
            const SizedBox(height: 18),
            Expanded(child: Center(child: Image.asset('assets/futuristic_boot.png', width: 200, height: 200, errorBuilder: (_, __, ___) => const Icon(Icons.emoji_people, size: 90)))),
          ],
        ),
      ),
    );
  }
}

class GalleryTab extends StatelessWidget {
  GalleryTab({super.key});
  final CollectionReference photos = FirebaseFirestore.instance.collection('photos');

  @override
  Widget build(BuildContext context) {
    return StreamBuilder<QuerySnapshot>(
      stream: photos.orderBy('timestamp', descending: true).snapshots(),
      builder: (context, snap) {
        if (snap.hasError) return const Center(child: Text("Fehler beim Laden"));
        if (!snap.hasData) return const Center(child: CircularProgressIndicator());
        final docs = snap.data!.docs;
        if (docs.isEmpty) return const Center(child: Text("Noch keine Fotos — sei der Erste!"));
        return GridView.builder(
          padding: const EdgeInsets.all(8),
          gridDelegate: const SliverGridDelegateWithFixedCrossAxisCount(crossAxisCount: 2, mainAxisSpacing: 8, crossAxisSpacing: 8),
          itemCount: docs.length,
          itemBuilder: (context, idx) {
            final data = docs[idx].data() as Map<String, dynamic>;
            final url = data['url'] as String?;
            return GestureDetector(
              onTap: () {
                if (url != null) {
                  Navigator.of(context).push(MaterialPageRoute(builder: (_) => FullscreenImage(url: url)));
                }
              },
              child: Container(
                decoration: BoxDecoration(borderRadius: BorderRadius.circular(12), color: Colors.black12),
                child: url == null
                    ? const Icon(Icons.broken_image)
                    : ClipRRect(borderRadius: BorderRadius.circular(12), child: Image.network(url, fit: BoxFit.cover, loadingBuilder: (ctx, child, progress) {
                        if (progress == null) return child;
                        return const Center(child: CircularProgressIndicator());
                      })),
              ),
            );
          },
        );
      },
    );
  }
}

class FullscreenImage extends StatelessWidget {
  final String url;
  const FullscreenImage({super.key, required this.url});
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(),
      body: Center(child: InteractiveViewer(child: Image.network(url))),
    );
  }
}

// --- Game Tab ---
class GameTab extends StatefulWidget {
  const GameTab({super.key});
  @override
  State<GameTab> createState() => _GameTabState();
}

class _GameTabState extends State<GameTab> with SingleTickerProviderStateMixin {
  double _bootX = 0;
  double _bootY = 0;
  double _velocityX = 0;
  double _velocityY = 0;
  bool _flying = false;
  double _gravity = 600; // px/s^2
  double _best = 0;
  final CollectionReference scores = FirebaseFirestore.instance.collection('scores');

  @override
  void initState() {
    super.initState();
    _loadBest();
  }

  Future<void> _loadBest() async {
    final q = await scores.orderBy('distance', descending: true).limit(1).get();
    if (q.docs.isNotEmpty) {
      setState(() => _best = (q.docs.first['distance'] ?? 0) + 0.0);
    }
  }

  void _startThrow(Offset velocity) {
    // velocity in px/s
    setState(() {
      _bootX = 0;
      _bootY = 0;
      _velocityX = velocity.dx;
      _velocityY = -velocity.dy; // upwards
      _flying = true;
    });
    _simulate();
  }

  void _simulate() async {
    final tick = 1 / 60;
    double time = 0;
    while (_flying) {
      await Future.delayed(Duration(milliseconds: (tick * 1000).round()));
      time += tick;
      setState(() {
        _bootX += _velocityX * tick;
        _bootY += _velocityY * tick + 0.5 * _gravity * tick * tick;
        _velocityY += _gravity * tick;
        if (_bootY > 400) {
          // landed
          _flying = false;
          double distance = _bootX.clamp(0, double.infinity);
          _onLanded(distance);
        }
      });
    }
  }

  Future<void> _onLanded(double distance) async {
    // store score
    try {
      await scores.add({'distance': distance, 'timestamp': FieldValue.serverTimestamp()});
      if (distance > _best) setState(() => _best = distance);
      ScaffoldMessenger.of(context).showSnackBar(SnackBar(content: Text("Wurf: ${distance.toStringAsFixed(0)} px")));
    } catch (e) {
      if (kDebugMode) print("Score upload failed: $e");
    }
  }

  Offset? _startDrag;
  Offset? _endDrag;
  @override
  Widget build(BuildContext context) {
    return GestureDetector(
      onPanStart: (details) {
        _startDrag = details.localPosition;
      },
      onPanUpdate: (details) {
        _endDrag = details.localPosition;
      },
      onPanEnd: (details) {
        if (_startDrag != null && _endDrag != null) {
          final swipe = _endDrag! - _startDrag!;
          // build velocity: scale swipe to px/s
          final v = swipe * 6.0; // tuning factor
          _startThrow(Offset(v.dx, v.dy));
        }
        _startDrag = null;
        _endDrag = null;
      },
      child: Container(
        color: Colors.black,
        child: Stack(
          children: [
            Positioned.fill(child: Center(child: Column(
              mainAxisAlignment: MainAxisAlignment.center,
              children: [
                Text("Stiefel-Weitwurf", style: Theme.of(context).textTheme.headlineSmall),
                const SizedBox(height: 6),
                Text("Wische! Stärke + Winkel bestimmen den Flug.", style: Theme.of(context).textTheme.bodyMedium),
                const SizedBox(height: 16),
                Text("Best: ${_best.toStringAsFixed(0)} px", style: Theme.of(context).textTheme.bodyLarge),
              ],
            ))),
            // ground
            Positioned(bottom: 0, left: 0, right: 0, height: 6, child: Container(color: Colors.greenAccent.withOpacity(0.6))),
            // boot
            Positioned(
              left: _bootX,
              top: 200 + _bootY,
              child: _flying || _bootX != 0 ? Icon(Icons.emoji_emotions, size: 48) : Icon(Icons.emoji_emotions, size: 48),
            ),
            // leaderboard preview
            Positioned(top: 12, right: 12, child: ElevatedButton(
              onPressed: () => _showTopScores(context),
              child: const Text("Bestenliste"),
            )),
          ],
        ),
      ),
    );
  }

  void _showTopScores(BuildContext context) {
    showModalBottomSheet(context: context, builder: (_) {
      return SizedBox(
        height: 400,
        child: Column(
          children: [
            const SizedBox(height: 8),
            const Text("Tagesbestenliste"),
            Expanded(
              child: StreamBuilder<QuerySnapshot>(
                stream: scores.orderBy('distance', descending: true).limit(10).snapshots(),
                builder: (ctx, snap) {
                  if (!snap.hasData) return const Center(child: CircularProgressIndicator());
                  final docs = snap.data!.docs;
                  return ListView.builder(
                    itemCount: docs.length,
                    itemBuilder: (c, i) {
                      final d = docs[i];
                      final dist = (d['distance'] ?? 0).toDouble();
                      return ListTile(leading: Text("${i+1}"), title: Text("${dist.toStringAsFixed(0)} px"));
                    },
                  );
                },
              ),
            ),
          ],
        ),
      );
    });
  }
}

// --- Riesenstiefel Info ---
class RiesenstiefelInfoTab extends StatelessWidget {
  const RiesenstiefelInfoTab({super.key});

  @override
  Widget build(BuildContext context) {
    return SingleChildScrollView(
      padding: const EdgeInsets.all(18),
      child: Column(
        crossAxisAlignment: CrossAxisAlignment.start,
        children: [
          Text("Riesenstiefel von Döbeln", style: Theme.of(context).textTheme.headlineSmall),
          const SizedBox(height: 12),
          Text(_bigBootText, style: Theme.of(context).textTheme.bodyLarge),
          const SizedBox(height: 12),
          ElevatedButton.icon(
            onPressed: () {
              // copy coordinates to clipboard or open maps?
            },
            icon: const Icon(Icons.map),
            label: const Text("Zum Standort (Rathaus)"),
          ),
          const SizedBox(height: 16),
          const Text("Challenge:", style: TextStyle(fontWeight: FontWeight.bold)),
          const SizedBox(height: 6),
          const Text("Mach ein Selfie mit dem Riesenstiefel und poste es in der Galerie mit #RiesenstiefelChallenge — die wildesten Pics kommen in unsere Hall of Fame!"),
        ],
      ),
    );
  }
}

const String _bigBootText = """
Der Riesenstiefel von Döbeln? Ja, genau der — und der ist so nice, dass man ihn kaum übersehen kann. Stell dir vor: riesig, ein bisschen shabby-chic, und trotzdem total kultig. Kein langweiliges Denkmal, sondern ein Symbol für die lokale Kreativität: Handwerk, Humor und ein Schuss Übermut. 

Der Stiefel wird gern als Fotospot genutzt (perfekt für coole Selfies), und er steht nah am Rathaus — ein super Treffpunkt für kleine Foto-Missionen. Tipp: Mach unbedingt ein Foto aus der Hocke, dann wirkt der Boot noch krasser. 

Challenge: Poste dein Foto mit #RiesenstiefelChallenge in der Galerie — die kreativsten Shots feiern wir im App-Feed!
""";
