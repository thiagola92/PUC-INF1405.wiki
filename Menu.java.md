The first window to appear, give you two options: run as client, run as server.

Constructor
```Java
	public Menu() {
		this.setVisible(true);
		this.setResizable(false);
		this.setLayout(new FlowLayout());
		this.setDefaultCloseOperation(EXIT_ON_CLOSE);
		
		this.client = new JButton(Language.player);
		this.server = new JButton(Language.server);
		
		client.addActionListener((ActionEvent e) -> {
			new Translator(4, "127.0.0.1");
			this.setVisible(false);
		});
		
		server.addActionListener((ActionEvent e) -> {
			new ConnectionReceiver(4, 2);
			this.setVisible(false);
		});
		
		this.add(client);
		this.add(server);
		
		this.pack();
	}

}
```